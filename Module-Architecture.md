# Module Architecture

## Table of Contents

1. [Overview](#overview)
2. [Components](#components)
 1. [Request Manager](#request-manager)
  1. [Description](#description)
  2. [Responsibilities](#responsibilities)
 1. [Facial Recognition Service Manager](#facial-recognition-service-manager)
  1. [Description](#facial-recognition-service-manager#description)

## Overview

![Facilitator module architecture.](http://i.imgur.com/zOUCErE.png)

The module is divided into several components. Novel components produced by Facilitator developers are highlighted here in yellow. To simplify web service design and construction, the architecture makes use of a REST framework that is depicted here as Jersey, a popular and well-regarded Java framework. Most communication will make use of the framework but it may be avoided in some cases.

In general, the Facilitator should lack persistent state data and should be developed in service of maintaining this characteristic. This enables the Facilitator to be multithreaded throughout on a per-request basis.

## Components

What follows is a description of the purpose and connectivity of each of the components shown in the architecture diagram.

### Request Manager

#### Description

The primary responsibility of the Request Manager is to communicate with the Authentication Server and manage requests and responses therein. When a request is received, the Request Manager spawns a new thread in which the request will be serviced. It invokes the Facial Recognition Service Manager or *FRSM* appropriately to service the request.

The Request Manager will be responsible for unpacking incoming JSON messages and passing the data to the FRSM. When the FRSM returns, the Request Manager will have to assemble a JSON message response before sending it to the Authentication Server.

#### Responsibilities

1. The Request Manager is the *only* component in the Facilitator that communicates directly with the Authentication Server.
2. Threads are created per request in the Request Manager.
3. Threads are terminated only in the Request Manager and only after a response has been issued to the Authentication Server.
4. The Request Manager decomposes or unpacks JSON messages into relevant Java types for use in the rest of the Facilitator.
5. Data returned to the Request Manager is composed into a JSON message and dispatched as a response to the Authentication Server.
6. The Request Manager decides if an error condition has arose. In general, data returned to the Request Manager features diagnostic metrics. It is the sole responsibility of the Request Manager to decide if an error condition has been met and what error code or message is appropriate to send in the response.

### Facial Recognition Service Manager

#### Description

The FRSM is responsible for keeping a pool of Facial Recognition Service Handlers, polling them, and computing their responses in aggregate to produce an overall result. The FRSM coordinates the training and verification procedures across multiple varied facial recognition services.

#### Responsibilities

1. The FRSM creates and maintains a pool of Facial Recognition Service Handlers, one per facial recognition service, upon instantiation.
2. The FRSM will make available a training function that trains all responsive FR services.
 1. The FRSM will return an overall status of *untrained* until all responsive FR services have been sufficiently trained.
 2. During training, the FRSM will not be concerned should one or more FR services be persistently unresponsive such that it cannot be sufficiently trained. That is, unresponsive services will not by themselves make the FRSM return a status of untrained *except* in the case where *all* services are unresponsive. In that case, the FRSM will always return a status of untrained.
1. The FRSM will make available a verify function that attempts to determine whether a supplied photo depicts the person corresponding to the supplied person IDs.
 1. The FRSM will poll all the services for which it has been supplied a service ID and person ID.
 2. The FRSM will use the confidence values in the responses of each service to compute and return an overall confidence value along with a boolean value that is true if and only if the person was determined to be a positive match. The overall confidence and boolean are determined according to the Confidence Algorithm (see below).
 3. Should one or more previously trained services be unresponsive during verification, this will not affect the overall confidence or yield a result of "no match" *except* in the cases where no service is responsive or no service IDs were supplied. These cases will always produce a result of 0 confidence and "no match".
 4. Should there be no responsive services, metrics will be returned to the Request Manager indicating the condition.
 5. Should no service IDs be supplied, metrics will be returned to the Request Manager indicating the condition.

#### Confidence Algorithm

***This is a proposal and may change.***

Because multiple services must eventually be supported, it is necessary to, by some means, come to a conclusion given varied confidence values from different services. There are three main ideas.

##### Consensus

Consensus (that is, all services respond with the person ID supplied by the Authentication Server) should be required. In the way they are being used here, most facial recognition services do not respond with a person ID but rather take a person ID and produce a confidence value. However, should any service be capable of producing a person ID other than the one supplied and it does so, then the FRSM will respond with "no match" and a confidence value of 0.

##### Overall Confidence

Because different services will tend to yield different confidence values given the same photo and person ID, it is necessary to produce an overall confidence value that combines the varied results. This will simply be the mean of all the confidence values. Specifically, the sum of all the confidence values returned divided by the number of services that responded. (Unresponsive services should not be considered unless no services respond, which should produce an overall confidence of 0.)

##### Overall Confidence Cutoff

The simplest way to determine a match is if the overall confidence exceeds a certain threshold or *cutoff*. Succinctly, there is a match if Confidence >= Cutoff. Because confidence values from different services may have varying significance, it may not be appropriate to compare them all to the same cutoff. Consequently, a cutoff for each service should be determined. This may be in the service's documentation or it might require experimentation. The overall cutoff can be produced by calculating the mean of the individual cutoffs of the services that responded. (Again, unresponsive services should not be considered.)

Thus, there is a match if and only if the Overall Confidence >= Overall Confidence Cutoff.

### Facial Recognition Service Handler

#### Description

The Facial Recognition Service Handlers, or just *Handlers* for short, provide a standard interface through which the FRSM can interact with varied service APIs and the services can likewise pass results to the FRSM. They must all behave consistently with respect to each other.

In practice, Handlers will likely inherit from an abstract base class, thus ensuring consistency.

#### Responsibilities

1. Any one handler will Facilitate communication with exactly one facial recognition service.
2. Handlers will have an adjustable network timeout length (possibly taken during construction) that will determine how long to wait for responses from their respective services.
3. Handlers will make available a training function.
 1. The training function will always take a person ID as an argument.
 2. The function will take a variable length list of photos as an argument.
 3. The Handler will compose this information such that it can be used to issue a request to the facial recognition service, either through a web API or an SDK.
 4. When a response is received, the function will return a boolean indicating whether or not the service is trained for the person.
 5. If the service does not respond, the function will return a status of untrained and a metric indicating that the service did not respond.
1. Handlers will make available a verify function.
 1. The verify function will always take a person ID as an argument.
 2. The verify function will always take exactly one photo as an argument.
 3. The Handler will compose this information such that it can be used to issue a request to the facial recognition service, either through a web API or an SDK.
 4. When a response is received, the function will return a confidence value and a person ID. In the case that the service does not issue a person ID at this time, the function will return the person ID that was given as an argument to the function unchanged.
 5. If the service does not respond, the function will return a confidence value of 0 and a metric indicating that the service did not respond.
1. Handlers will make available a getter that returns the name of the facial recognition service. This will also be used as the ID for the facial recognition service.
2. Handlers will make available a getter that returns the cutoff chosen for its respective facial recognition service as a floating point number between 0 and 1, inclusive.