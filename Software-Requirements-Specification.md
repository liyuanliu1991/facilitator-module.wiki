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

![Context diagram for facial recognition training.](http://i.imgur.com/n8p8k00.png)

1. Authentication sends user’s image urls to train the server
2. Facilitator checks three servers’ status
3. Facilitator sends request to create a person and train it.
4. Servers return training results (person id) to Facilitator.
5. Facilitator returns training results to Authentication.

#### Image recognition

![Context diagram for image recognition.](http://i.imgur.com/vWi1tsD.png)

1. Authentication requests and send image url for recognition
2. Facilitator checks three servers’ status
3. Facilitator requests (image url and person id) to the server.
4. Each server responses the recognition result to facilitator
5. Facilitator selects the best result.
6. Facilitator send the best recognition result to Authentication.

### Requirements Statement

| Req.<br>No. | Requirement                               | Actors                        | Use<br>Case(s) |
|:-----------:|-------------------------------------------|:-----------------------------:|---------------:|
| 1           | Facilitator receives training URLs.       | Authentication<br>Facilitator | #2             |
| 2           | Facilitator requests face training.       | Facilitator<br>Server         | #3             |
| 3           | Facilitator receives training results.    | Facilitator<br>Server         | #4             |
| 4           | Facilitator returns training result.      | Authentication<br>Facilitator | #5             |
| 5           | Facilitator receives recognition request. | Authentication<br>Facilitator | #7             |
| 6           | Facilitator requests face recognition.    | Facilitator<br>Server         | #8             |
| 7           | Facilitator receives recognition results from servers. | Facilitator<br>Server | #9 |
| 8 | Facilitator selects the best result and return to Authentication. | Authentication<br>Facilitator | #10 |
| 9           | Facilitator checks the servers' status.   | Facilitator<br>Server         | #11            |

### Use Case Diagram
![Use case diagram.](http://i.imgur.com/ptWvKEU.png)

### Use Case Description

#### Use case 1: Train Server

<table>
<tr>
    <td>Brief description</td>
    <td>Facilitator receives images' URL of each user and sends these URLs to servers to create a person and train it. Facilitator gets person ID from servers and returns it to Authentication.</td>
</tr>
<tr>
    <td>Actors</td>
    <td>
        Authentication<br>
        Facilitator<br>
        Servers
    </td>
</tr>
<tr>
    <td>Preconditions</td>
    <td>
        1. The servers are available for training.<br>
        2. User's image can be detected.
    </td>
</tr>
<tr>
    <td>Main flow</td>
    <td>
        1. Facilitator receives user's image URLs from Authentication.<br>
        2. Facilitator checks available server status.<br>
        3. Facilitator sends training request using JSON object to server.<br>
        4. Facilitator receives the training results from servers.<br>
        5. Facilitator checks if the training results are legal or not.<br>
        6. Facilitator returns the training results to Authentication.
    </td>
</tr>
<tr>
    <td>Alternative flow</td>
    <td>
        2a. Server returns unavailable status.<br>
        &nbsp;&nbsp;&nbsp;&nbsp; 2a.1 Facilitator returns server unavailable to Authentication.<br>
        3a. Some user's images are unavailable.<br>
        &nbsp;&nbsp;&nbsp;&nbsp; 3a.1 Facilitator returns which image can't be detected to Authentication and requests to send again.
    </td>
</tr>
<tr>
    <td>Post-conditions</td>
    <td>Authentication receives training results successfully.</td>
</tr>
</table>

#### Use case 2: Receive URLs

<table>
<tr>
    <td>Brief description</td>
    <td>Facilitator receives user's image URLs from Authentication.</td>
</tr>
<tr>
    <td>Actors</td>
    <td>
        Authentication<br>
        Facilitator
    </td>
</tr>
<tr>
    <td>Preconditions</td>
    <td>Authentication sends the URLs successfully.</td>
</tr>
<tr>
    <td>Main flow</td>
    <td>
        1. Authentication sends 5 image URLs with JSON format to Facilitator.
    </td>
</tr>
<tr>
    <td>Alternative flow</td>
    <td>N/A</td>
</tr>
<tr>
    <td>Post-conditions</td>
    <td>N/A</td>
</tr>
</table>

#### Use case 3: Request Face Training

<table>
<tr>
    <td>Brief description</td>
    <td>Facilitator requests the servers to create a person, add the user's images, and train this person.</td>
</tr>
<tr>
    <td>Actors</td>
    <td>
        Facilitator<br>
        Servers
    </td>
</tr>
<tr>
    <td>Preconditions</td>
    <td>
        1. The servers are available for training.<br>
        2. The servers can detect the images successfully.
    </td>
</tr>
<tr>
    <td>Main flow</td>
    <td>
        1. Facilitator checks servers' status.<br>
        2. Facilitator sends training request using JSON format to server.
    </td>
</tr>
<tr>
    <td>Alternative flow</td>
    <td>
        1a. Server returns unavailable status.<br>
        &nbsp;&nbsp;&nbsp;&nbsp; 1a.1 Facilitator returns server unavailable to Authentication.<br>
        2a. Some user's images are unavailable.<br>
        &nbsp;&nbsp;&nbsp;&nbsp; 2a.2 Facilitator returns which image can't be detected to Authentication and requests to send again.
    </td>
</tr>
<tr>
    <td>Post-conditions</td>
    <td>The servers train the person successfully.</td>
</tr>
</table>

#### Use case 4: Receive Training Result

<table>
<tr>
    <td>Brief description</td>
    <td>Facilitator receives the training results (person ID) from servers.</td>
</tr>
<tr>
    <td>Actors</td>
    <td>
        Facilitator<br>
        Servers
    </td>
</tr>
<tr>
    <td>Preconditions</td>
    <td>The servers have trained the person successfully.</td>
</tr>
<tr>
    <td>Main flow</td>
    <td>
        1. The servers send person ID to Facilitator.
    </td>
</tr>
<tr>
    <td>Alternative flow</td>
    <td>N/A</td>
</tr>
<tr>
    <td>Post-conditions</td>
    <td>N/A</td>
</tr>
</table>

#### Use case 5: Return Training Results

<table>
<tr>
    <td>Brief description</td>
    <td>Facilitator returns the training result to Authentication.</td>
</tr>
<tr>
    <td>Actors</td>
    <td>
        Authentication<br>
        Facilitator
    </td>
</tr>
<tr>
    <td>Preconditions</td>
    <td>The servers have been trained successfully.</td>
</tr>
<tr>
    <td>Main flow</td>
    <td>
        1. Facilitator sends the training result (person ID) to Authentication with JSON format.
    </td>
</tr>
<tr>
    <td>Alternative flow</td>
    <td>N/A</td>
</tr>
<tr>
    <td>Post-conditions</td>
    <td>N/A</td>
</tr>
</table>

#### Use case 6: Image Recognition

<table>
<tr>
    <td>Brief description</td>
    <td>Facilitator receives user's image URLs and person ID (get after training) from Authentication then send them to servers to create a person and train it. According to the person ID and image, server decide whether the face belongs to the same person or not. The server returns true/false and confidence to Facilitator. Facilitator selects the best result from servers and returns it to Authentication.</td>
</tr>
<tr>
    <td>Actors</td>
    <td>
        Authentication<br>
        Facilitator<br>
        Servers
    </td>
</tr>
<tr>
    <td>Preconditions</td>
    <td>
        1. The servers are available.<br>
        2. The person has been created in server.<br>
        3. The image can be detected successfully.
    </td>
</tr>
<tr>
    <td>Main flow</td>
    <td>
        1. Facilitator receives user's image and person ID from with JSON format Authentication.<br>
        2. Facilitator checks the servers' status.<br>
        3. Facilitator sends recognition request using JSON object to servers.<br>
        4. Facilitator receives the recognition results from servers.<br>
        5. Facilitator selects the best result from servers.<br>
        6. Facilitator returns the best result (true/false) to Authentication.
    </td>
</tr>
<tr>
    <td>Alternative flow</td>
    <td>
        2a. Server returns unavailable status.<br>
        &nbsp;&nbsp;&nbsp;&nbsp; 2a.1 Facilitator returns server unavailable to Authentication.<br>
        3a. Some user's images are unavailable.<br>
        &nbsp;&nbsp;&nbsp;&nbsp; 3a.1 Facilitator returns which image can't be detected to Authentication and requests to send again.
        3b. The person doesn't exist in server.
        &nbsp;&nbsp;&nbsp;&nbsp; 3b.1 Facilitator returns the person doesn't exist in server.
    </td>
</tr>
<tr>
    <td>Post-conditions</td>
    <td>Authentication receives recognition results successfully.</td>
</tr>
</table>

#### Use case 7: Receive Recognition URL

<table>
<tr>
    <td>Brief description</td>
    <td>Facilitator receives user's image URL and person ID from Authentication.</td>
</tr>
<tr>
    <td>Actors</td>
    <td>
        Authentication<br>
        Facilitator
    </td>
</tr>
<tr>
    <td>Preconditions</td>
    <td>Authentication sends the URL successfully.</td>
</tr>
<tr>
    <td>Main flow</td>
    <td>
        1. Authentication sends user's image URL with JSON format to Facilitator.
    </td>
</tr>
<tr>
    <td>Alternative flow</td>
    <td>N/A</td>
</tr>
<tr>
    <td>Post-conditions</td>
    <td>N/A</td>
</tr>
</table>

#### Use case 8: Request Face Recognition

<table>
<tr>
    <td>Brief description</td>
    <td>Facilitator sends recognition request to servers.</td>
</tr>
<tr>
    <td>Actors</td>
    <td>
        Facilitator<br>
        Servers
    </td>
</tr>
<tr>
    <td>Preconditions</td>
    <td>
        1. The servers are available.<br>
        2. The person has been created in server.<br>
        3. The image can be detected successfully.
    </td>
</tr>
<tr>
    <td>Main flow</td>
    <td>
        1. Facilitator checks servers' status.<br>
        2. Facilitator sends recognition request using JSON format to servers.
    </td>
</tr>
<tr>
    <td>Alternative flow</td>
    <td>
        1a. Server returns unavailable status.<br>
        &nbsp;&nbsp;&nbsp;&nbsp; 1a.1 Facilitator returns server unavailable to Authentication.<br>
        2a. Some user's images are unavailable.<br>
        &nbsp;&nbsp;&nbsp;&nbsp; 2a.1 Facilitator returns which image can't be detected to Authentication and requests to send again.
        2b. The person doesn't exist in server.
        &nbsp;&nbsp;&nbsp;&nbsp; 2b.1 Facilitator returns the person doesn't exist in server.
    </td>
</tr>
<tr>
    <td>Post-conditions</td>
    <td>All three return the recognition results successfully.</td>
</tr>
</table>

#### Use case 9: Receive Recognition Results

<table>
<tr>
    <td>Brief description</td>
    <td>Facilitator receives the recognition results (true/false, confidence) from servers.</td>
</tr>
<tr>
    <td>Actors</td>
    <td>
        Facilitator<br>
        Servers
    </td>
</tr>
<tr>
    <td>Preconditions</td>
    <td>User's image URLs and person ID have been sent to available servers.</td>
</tr>
<tr>
    <td>Main flow</td>
    <td>
        1. Facilitator receives the recognition result from each server.
    </td>
</tr>
<tr>
    <td>Alternative flow</td>
    <td>N/A</td>
</tr>
<tr>
    <td>Post-conditions</td>
    <td>N/A</td>
</tr>
</table>

#### Use case 10: Select and Return the Best Result

<table>
<tr>
    <td>Brief description</td>
    <td>Facilitator analyzes and selects the best recognition result which was returned from servers. Facilitator returns the best result (true/false) to Authentication.</td>
</tr>
<tr>
    <td>Actors</td>
    <td>
        Authentication<br>
        Facilitator
    </td>
</tr>
<tr>
    <td>Preconditions</td>
    <td>The servers return the recognition results to Facilitator.</td>
</tr>
<tr>
    <td>Main flow</td>
    <td>
        1. Facilitator analyzes the results from servers.<br>
        2. Facilitator selects the best result of each user.<br>
        3. Facilitator returns the best result to Authentication.
    </td>
</tr>
<tr>
    <td>Alternative flow</td>
    <td>N/A</td>
</tr>
<tr>
    <td>Post-conditions</td>
    <td>N/A</td>
</tr>
</table>