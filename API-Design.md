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

### GET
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

### GET By Other ID
`{base}/resources/otherResource?otherIdName=:id`

This endpoint format will rarely be used, if ever.

## Status Codes

### GET
* 200 - Successfully retrieved item by ID
* 400 - A bad request was given
    * Example: Path ID does not follow the expected format
* 404 - ID was correct format, but item with that ID could not be found
* 5xx - Exception occurred

### POST
* 201 - Successfully created item specified by user. Return the created object
* 400 - A bad request was given
    * Example: One of the values requested on the created object fails validation
* 5xx - Exception occurred

### PUT
* 200 - Successfully replaced item with the given ID with given body
* 201 - Successfully created item with the given ID and given body if no item with that ID existed
* 400 - A bad request was given
    * Example: One of the values requested on the created object fails validation
* 5xx - Exception occurred

### PATCH
* 200 - Successfully updated given values on item with the given ID. Return the newly updated object
* 400 - A bad request was given
    * Example: One of the values requested on the created object fails validation
* 409 - A conflict occurred
    * Example: Trying to update a missing or deleted resource
* 5xx - Exception occurred

### Action
* 200 - Successfully ran or began the action against the requested item
* 400 - A bad request was given
    * Example: Path ID does not follow the expected format
* 5xx - Exception occurred

### GET By Other ID
* 200 - Successfully retrieved item or items by another ID
* 200 - No results. Successfully hit the endpoint, but no results were found. Return an empty object
* 400 - A bad request was given
    * Example: Path ID does not follow the expected format
* 5xx - Exception occurred
