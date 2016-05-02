# Errata and Suggested Revisions

## Access Methods

### `/train`: Lack of clarity in returning multiple image-related errors

When using multiple facial recognition services, multiple and different image-related errors may be generated. Indeed, it is possible that some facial recognition services may themselves be able to generate multiple different errors at a time. These errors are meant to be communicated back to the Authentication Server in an array of `ImageResult` fields where one error code may accompany each `ImageResult`. In the event of multiple errors, it is unclear if multiple `ImageResult` fields may be generated for a single image or if just one for each image should be selected.

This is unlikely to be an issue for iteration 1, where we are intending to support just one facial recognition service, but for future iterations a solution will be needed. For the sake of timely resolution of these errors, it is our suggestion that it be properly supported to respond with multiple errors per image at a time. Rather than using multiple `ImageResult` fields for this purpose, it is our suggestion that each `ImageResult` field contain a variable-length array of `appCode`-`message` pairs. This will reduce data redundancy.

## Exception Dictionary

### HTTP status codes and image-related errors

An HTTP status code is specified to accompany the image errors generated if a facial recognition service rejects an image. However, while there can be multiple different image-related errors in a `/train` response, there can be only one HTTP code in the response header. It is unclear if these HTTP codes are meant to be produced for training (where multiple image errors can be returned) or, if so, which HTTP code should be used.

This may be an excessively expansive use of HTTP status codes, which are nominally meant to bear information relating to the state of the connection between server and client. Using it for this purpose may be in error and indeed at least one code used conflicts with a preexisting standard HTTP code.

Our suggestion is to not use HTTP status codes for this purpose and to instead rely exclusively on what is presently called "appCode" for conveying image-related errors.

### Image-related error messages in responses

This is of low importance.

It is dictated which message is to be used to accompany any given `appCode`. Given that the interface specification makes these definitions known, the `message` field is redundant.

It is our suggestion that the responsibility of generating the message be shifted to the Authentication Server, where they can index into a dictionary (or similar structure) using the `appCode`. The `message` field can then either be removed or its contents can be at the discretion of the Facilitator implementation.