# Module Architecture

## Overview

![Facilitator module architecture.](http://i.imgur.com/zOUCErE.png)

The module is divided into several components. Novel components produced by Facilitator developers are highlighted here in yellow. To simplify web service design and construction, the architecture makes use of a REST framework that is depicted here as Jersey, a popular and well-regarded Java framework. Most communication will make use of the framework but it may be avoided in some cases.

## Components

What follows is a description of the purpose and connectivity of each of the components shown in the architecture diagram.

### Request Manager

The primary responsibility of the Request Manager is to communicate with the Authentication Server and manage requests and responses therein. When a request is received, the Request Manager spawns a new thread in which the request will be serviced. It invokes the Facial Recognition Service Manager or *FRSM* appropriately to service the request.

The Request Manager will be responsible for unpacking incoming JSON messages and passing the data to the FRSM. When the FRSM returns, the Request Manager will have to assemble a JSON message response before sending it to the Authentication Server.