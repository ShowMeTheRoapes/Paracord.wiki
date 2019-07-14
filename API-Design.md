# Paracord API Design

This page is to outline the design of the Paracord application's REST API. This document is as much for consumers of the API as it is for the developers of this project to use as a reference when building the application.

## API Language
The Paracord API is RESTful. All requests to the API should be in JSON format. All responses from the API will be in JSON format.

## API Response Format

### Non-Successful Responses
All responses with a status code other than 2xx will be of the form:
```json
{
   "error_message": "The error message"
}
```

### Successful Responses
All responses with a status code of 2xx will be of the form:
```
{
   "url": "The URL the user accessed to receive this response",
   "document_count": "Number of documents returned",
   "page": "Page number, if results exist and there are enough for more than a single page",
   "next_page": "The URL for the next page, if enough results for more than one page and not on the last page",
   "prev_page": "The URL for the previous page, if enough results for more than one page and not on the first page",
   "results": "An array of all results returned. If no results, returns an empty array"
}
```

## Endpoint Structure

### Get By ID
`{base}/resources/:id`

The resource will always be plural.

### POST
`{base}/resources`

The user will utilize the POST method when they would like to create a new instance of the resource.

### PUT
`{base}/resources/:id`

The user will utilize the PUT method when they would like to completely replace whatever resource has the given ID with whatever values they supply. 

### PATCH
`{base}/resources/:id`

The user will utilize the PATCH method when they would like to update one or more specific values of the resource with the given ID without affecting any other properties.

### Actions
`{base}/resources/:id/action`

These endpoints should be infrequent, but if there is an action that we want the users to be able to invoke on specific resources, this is how the endpoint will be formatted. **These will *always* require the POST method.**

### Get By Other ID
`{base}/resources/otherResource?otherIdName=:id`

This endpoint format will rarely be used, if ever.

## Status Codes

