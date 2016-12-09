# Communication
In this part we explain how communication with DIVAServices is performed, what routes are available in general and how to interact with DIVAServices.
## Introduction
DIVAServices is a RESTFul Web Service, this means all communcation is performed using standard HTTP request (in our case mainly GET and POST requests).

If you are only interested in a technical overview of the available routes you can access the [OpenAPI](https://www.openapis.org/) configuration file available here: [swagger.json](https://github.com/lunactic/DIVAServices/blob/release-1.1/conf/swagger.json).

In the following subchapters we explain the different default routes that are available.

### Root information
**/**

### Collection information
#### /collections

Returns a list of all currently available collections in a JSON-Array:

**Example Response**
``` JSON
{
  "collections": [
    "test"
  ]
}
```

#### /collection/:collection
Returns detailed information about a collection.

**Example Response**
``` JSON
{
  "statusCode": 200,
  "statusMessage": "Collection is available",
  "percentage": 100
}
``` 

#### /collections/:collection/:execution
Creates a zip file containing all results of a specific execution that can be downloaded.

### Image Information
#### /images/check/:md5
Provides information about wheter or not an image is available.

**Example Response**
``` JSON
{
  "imageAvailable": true,
  "collection": "steepwarmarachnid"
}
```
#### /images/results/:md5

### Retrieving results
#### /collectionResultUrl

#### /detailResultUrl


## JSON Schemas
DIVAServices builds on [JSON-Schemas](http://json-schema.org/) to validate the integrity of most of its requests. The schemas are vailable in the [conf/schemas](https://github.com/lunactic/DIVAServices/tree/release-1.1/conf/schemas) folder in the repository.
For users of DIVAServices the following schemas are of interest:
 * *generalAlgorithmSchema.json*: contains the definition of the response of the root request to DIVAServices (e.g. the response you receive when going to http://divaservices.unifr.ch)
 * *detailsAlgorithmSchema.json*: contains the definition when creating a GET request to an existing algorithm 
 * *responseSchema.json*: contains the definition of the default response of a POST request to an algorithm

## Getting Information
All existing information can be received using HTTP GET requests.
The following default routes are available



## Uploading data

## Executing Methods

### Performing a POST request

### Getting the results