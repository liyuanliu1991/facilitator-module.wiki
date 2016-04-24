# Software Requirements Specification (SRS)
Version 1.0

## Introduction
### Purpose

This SRS describes the module function and nonfunctional requirements for version 1.0 of the Facilitator Module. This document is intended to be used by team members whom will implement and verify the system. In addition, this SRS is aimed at facilitating the communication with other teams of Face Recognition Project.

### Product Scope

Facilitator Module is a module in Face recognition project; to create software for helping instructor associate user’s id with their face. Facilitator can receive training and recognition request from Authentication module. After training, Authentication can send person id and image to Facilitator and then Facilitator return the result whether the person id and the image are same person.

### References

SRS template from <http://www.csc.villanova.edu/~tway/courses/csc4181/s2010/srs_template-1.doc>.

## Overall Description

### Module Functions

Facilitator use REST Protocol with JSON format to send and receive data between authentication and servers. Facilitator can receive training and recognition request from authentication. Facilitator may send the training request and pictures to the servers at the first time to train let servers know user’s face or send the recognition request to server to verify the user’s face with a person id.

To train the server, Facilitator sends the message in JSON format which contains a set of images (5 pictures per user), user name to server. The results (person id) of training will be return to Facilitator as well. After receiving the results, Facilitator will send the message in JSON format which the contains the person id, server name to authentication.

To recognize the user’s face, Facilitator receives user’s image url and person id from Authentication. Facilitator gets the recognition result (true/false) and confidence from each server. After Facilitator analyzed and the best result for each face has been selected, Facilitator will sends those information back to Authentication.

### Context Diagram

#### Train the server

![Server training diagram.](http://i.imgur.com/n8p8k00.png)