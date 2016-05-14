# Specification v. 1.0.1

1. [API Definition](#api-definition)
 1. [`/register` resource](#register-resource)
 2. [`/login` resource](#login-resource)
 3. [Type definitions](#type-definitions)
    1. [`facilitatorId`](#facilitatorid)
    2. [`picture`](#picture)
    3. [`error` and `pictureError`](#error-and-pictureerror)
 4. Error coding
1. [Errata and Suggested Revisions](#errata-and-suggested-revisions)

## API Definition

### `/register` resource

This resource only supports a `POST` request. Its purpose is to take a set of images and train them as new users with one or more facial recognition services. The specification at this point in time does not support the idea of partial training. That is, training either succeeds completely or fails completely. A consequence of this is that effort may need to be made to reverse training if some services succeeded when others failed or if any service was only partially trained when the service supports partial training.

#### Request

##### Header

`Content-Type:application/json`

##### Body

| Parameter Name | Parameter Type | Description | Exceptions |
|----------------|----------------|-------------|------------|
|`"pictures"`    | [`picture`](#picture) array | An array of base64-encoded images with associated unique ID. All images sent in any single request should correspond to the same person. | |

##### Example

        {
            "pictures": [
                {
                    "base64": "base64representationofanimage",
                    "pictureId": 1
                },
                {
                    "base64": "anotherimage",
                    "pictureId": 2
                }
            ]
        }

#### Response

##### Header

`Content-Type:application/json`

##### Body

| Parameter Name | Parameter Type | Description | Exceptions |
|----------------|----------------|-------------|------------|
|`"facilitatorIds"` | [`facilitatorId`](#facilitatorid) array | Returned only when training is successful. Contains one `facilitatorId` element with `facType` and `facId` for each facial recognition service trained. | |
|`"errors"` | [`error`](#error-and-pictureerror) and [`pictureError`](#error-and-pictureerror) array | Returned only when training is unsuccessful. Each element includes the ID identifying the image, an error code, and a standard message. | |
|`"success"` | boolean | True if training was successful (there were enough images and no images were rejected); false otherwise. | |

##### Example

            [
                "facilitatorIds": [
                    {
                        "facType": "face++",
                        "facId": "id of person for face++"
                    },
                    {
                        "facType": "MCS",
                        "facId": "id of person for MCS"
                    }
                ],
                "errors": [],
                "success": true
            ]

### `/login` resource

This resource only supports a `POST` request. Its purpose is to take a single image of a person and a set of credentials associating that person with one or more facial recognition services and return a decision on whether or not the person in the provided image is a match for the person in the images originally trained against those credentials.

#### Request

##### Header

`Content-Type:application/json`

##### Body

| Parameter Name | Parameter Type | Description | Exceptions |
|----------------|----------------|-------------|------------|
| [`"picture"`](#picture) | string | A base64-encoded image containing the face of a person. | |
| `"facilitatorIds"` | [`facilitatorId`](#facilitatorid) array | Contains one `facilitatorId` element with `facType` and `facId` for each facial recognition service previously trained. | |

##### Example

        {
            "picture": {
                "base64": "an image in base64",
                "pictureId": 3
            },
            "facilitatorIds": [
                {
                    "facType": "face++",
                    "facId": "id of person for face++"
                },
                {
                    "facType": "MCS",
                    "facId": "id of person for MCS"
                }
            ]
        }

#### Response

##### Header

`Content-Type:application/json`

##### Body

| Parameter Name | Parameter Type | Description | Exceptions |
|----------------|----------------|-------------|------------|
| `"success"` | boolean | True if verification was successful and resulted in a match; false otherwise. | |
| `"errors"` | [`error`](#error-and-pictureerror) and [`pictureError`](#error-and-pictureerror) array | Each `error` element has an `errorCode`, `errorMessage`, and (if it's an image-related error) a `pictureId`. | |

##### Example

            [
                "success": false,
                "errors": [
                    {
                        "errorCode": 1,
                        "errorMessage": "The image file is too large.",
                        "pictureId": 5
                    }
                ]
            ]

### Type definitions

#### `facilitatorId`

##### Member fields

| Field Name | Type | Description |
|------------|------|-------------|
| `"facType"` | string | The name or ID of a facial recognition service. |
| `"facId"` | string | A unique ID corresponding to an identity previously trained on the associated facial recognition service. |

##### Description

This type associates a facial recognition service with an ID number or string corresponding to an identity previously trained on that service. Training (see [`/register`](#register-resource)), when successful, returns one or more of these objects, one for each supported service. These are later sent back by the Authentication Server during verification (see [`/login`](#login-resource)) to be used to determine whether the accompanying picture in the request contains the face of the person previously trained to those services and IDs.

##### JSON Sample

In this version of the specification, `facilitatorId` objects are always in an array.

    "facilitatorIds": [
        {
            "facType": "face++",
            "facId": "4815162342"
        },
        {
            "facType": "betaface",
            "facId": "AHQ-7843"
        }
    ]

#### `picture`

##### Member fields

| Field Name | Type | Description |
|------------|------|-------------|
| `"base64"` | string | An image file encoded in base64. |
| `"pictureId"` | int | A unique ID associated with the image. (Generated and provided by the Authentication Server.) |

##### Description

Images must be sent from the Authentication Server to the Facilitator to perform training and verification with the facial recognition services. In this version of the specification, images are always sent as files in the body of the JSON request in base64 encoding. They are associated with a unique ID, generated and provided by the Authentication Server. This ID is used to track image-related errors. Specifically, when `error`s are sent back to the server because something was wrong with an image (it was too large, for example), those errors will be accompanied by the `pictureId` of the problematic image.

##### Sample JSON

Images are sent by the Authentication Server both as arrays and as individual objects.

    "picture": {
        "base64": "a base 64 encoding of an image file here",
        "pictureId": 1234
    }

#### `error` and `pictureError`

**Note:** `error` and `pictureError` are considered as distinct types in the source specification document. However, because the error codes are guaranteed not to overlap and because both types are supplied mixed together in a single array called `error` wherever they are used, we treat them as one type. Where the `errorCode` corresponds to an image-related error, a valid `pictureId` will accompany it.

##### Member fields

| Field Name | Type | Description |
|------------|------|-------------|
| `"errorCode"` | int | An error code corresponding to some applicable error condition that was encountered. |
| `"errorMessage"` | string | A standard message describing the error condition. |
| `"pictureId"` | int | The ID of the problematic image that caused the error, if applicable. Should only be used when `errorCode` corresponds to an image-related error condition. |

##### Description

While HTTP status codes can convey basic information about the state of the exchange between the Facilitator and the Authentication Server, it is valuable to pass along more detailed information so that problems produced by the Client or the Authentication Server can be resolved.

##### Sample JSON

`error` and `pictureError` types are always sent in a mixed array called `errors`.

    "errors": [
        {
            "errorCode": 5,
            "errorMessage": "A JSON tag is missing or formatted incorrectly.",
            "pictureId": null
        }
    ]

## Errata and Suggested Revisions

### Access Methods

#### `/register` request should preferably have a user ID

For any services that take an ID and can't generate their own, a meaningful user ID from the Authentication Server is preferable to having to generate one by some other means.

#### `/login` as a name makes little semantic sense for the function

It's understandable to want to keep names consistent but logging people in is not a good description for what the Facilitator is doing. The previously-used (in v. 0.9.4 of the spec) `/verify` was preferable and apparently consistent with the names the underlying facial recognition services use for their public API handles that perform the same function.

# Specification v. 0.9.4
(based on the interface negotiated among all teams)

## Errata and Suggested Revisions

### Access Methods

#### `/train`: Lack of clarity in returning multiple image-related errors

Added on 5/2/16  
Status: Unresolved

When using multiple facial recognition services, multiple and different image-related errors may be generated. Indeed, it is possible that some facial recognition services may themselves be able to generate multiple different errors at a time. These errors are meant to be communicated back to the Authentication Server in an array of `ImageResult` fields where one error code may accompany each `ImageResult`. In the event of multiple errors, it is unclear if multiple `ImageResult` fields may be generated for a single image or if just one for each image should be selected.

This is unlikely to be an issue for iteration 1, where we are intending to support just one facial recognition service, but for future iterations a solution will be needed. For the sake of timely resolution of these errors, it is our suggestion that it be properly supported to respond with multiple errors per image at a time. Rather than using multiple `ImageResult` fields for this purpose, it is our suggestion that each `ImageResult` field contain a variable-length array of `appCode`-`message` pairs. This will reduce data redundancy.

#### `VerifyError` type should be renamed, made consistent and used in `ImageResult`, elsewhere

Added on 5/4/16
Status: Unresolved

`VerifyError` (containing `appCode` and `message` fields) seems to be of the same type as the `appCode` and `message` in `ImageResult` and indeed we treat them as such. However, it shows up in `ImageResult` unwrapped (without enclosing braces). This difference presents additional overhead and difficulty when marshalling between JSON and its object representation. Consistent naming and formatting (preferably always as an array) is preferable in order to avoid the profusion of temporary objects, mixins, or custom serializers.

    "StatusCode": [
        {
            "code": 1234,
            "message": "PRINTER_ON_FIRE"
        }
    ]

Significance determined by its containing object.

### Exception Dictionary

#### No `appCode` specified for no error

Added on 5/4/16  
Status: Unresolved

It wouldn't be appropriate for this to be in the exception dictionary but as this is the only place the codes are listed, this observation goes here. Perhaps there is a comprehensive dictionary of codes used throughout the distributed system elsewhere but there is no code listed to fill in the `appCode` field when there is no error associated with an image or payload.

We will be using the code 1300 for this purpose in iteration 1.

#### HTTP status codes and image-related errors

Added on 5/2/16  
Status: Unresolved

An HTTP status code is specified to accompany the image errors generated if a facial recognition service rejects an image. However, while there can be multiple different image-related errors in a `/train` response, there can be only one HTTP code in the response header. It is unclear if these HTTP codes are meant to be produced for training (where multiple image errors can be returned) or, if so, which HTTP code should be used.

This may be an overly expansive use of HTTP status codes, which are nominally meant to bear information relating to the state of the HTTP transaction between server and client. Using it for this purpose may be in error and indeed at least one code used conflicts with a preexisting standard HTTP code.

Our suggestion is to not use HTTP status codes for this purpose and to instead rely exclusively on what is presently called "appCode" for conveying image-related errors.

#### HTTP status code of 452 ("Bad Tag") for incorrectly formatted JSON

Added on 5/2/16  
Status: Unresolved

The novel HTTP status code 452 is unnecessary. This eventuality is already covered by code 400 Bad Request for the case of incorrect syntax or 422 Unprocessable Entity for the case of correct syntax but incorrect or unexpected content.

#### Lack of general status code in response; too many different types of status code

Added on 5/2/16  
Status: Unresolved

For `/train`, there is no provision for a general status code in the response beyond the HTTP code in the header (that, as noted, isn't suitable for some application-specific purposes). There is one for `/verify` in the form of `VerifyError`, permitting responding with an array of error codes and corresponding English messages. There is also an `appCode` that accompanies `ImageResult`.

It is our recommendation that a status code be included in the response definition for `/train` so that the Facilitator can communicate exceptional error conditions or other information.

Further, we recommend that the different names for these status code fields (`appCode`, `VerifyError`) converge under just one name, perhaps simply `StatusCode`, that can accompany an `ImageResult` or a response for either `/train` or `/verify`. The field will always present as a variable-length array of such codes so that multiple applicable codes can be included, if necessary. As it is with our model HTTP codes, the meaning of the codes will be known from their definitions in the specification so the `message` field can either be omitted as redundant or left as a field for customized additional information about the source of the code it accompanies.

This will simplify the specification definition as well as processing and enumeration in the implementations that use them.

#### Additional status codes (re: `appCode`, `VerifyError`) requested

Added on 5/2/16  
Status: Unresolved

Status codes in addition to the existing ones may be valuable. We leave the code values to be decided by the various teams because we recognize that the Exception Dictionary for the Facilitator specification may not be complete and there may be other codes in use for other components in the system.

**Conditions**
- All facial recognition service(s) are unavailable or unresponsive.
- A `/verify` request was sent but could not be processed because the user has not yet been trained.
- A `/verify` request was sent and was processed successfully but the user is trained on some but not all facial recognition services. (They are now available for training.)
- A `/train` request was sent and was processed successfully but some facial recognition services were unavailable for training. (They may be available later.)

#### Image-related error messages in responses

Added on 5/2/16  
Status: Unresolved

This is of low importance.

It is dictated which message is to be used to accompany any given `appCode`. Given that the interface specification makes these definitions known, the `message` field is redundant.

It is our suggestion that the responsibility of generating the message be shifted to the Authentication Server, where they can index into a dictionary (or similar structure) using the `appCode`. The `message` field can then either be removed or its contents can be at the discretion of the Facilitator implementation.