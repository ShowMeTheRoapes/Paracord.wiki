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
```json
{
   "url": "The URL the user accessed to receive this response",
   "document_count": <Number of documents returned>,
   "page": <Page number, if results exist>,
   "next_page": "The URL for the next page, if enough results for more than one page and not on the last page",
   "prev_page": "The URL for the previous page, if enough results for more than one page and not on the first page",
   "results": <An array of all results returned. If no results, returns an empty array>
}
```

## Endpoint Structure


## Status Codes

