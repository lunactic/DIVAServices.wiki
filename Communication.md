# Communication
In this part we explain how communication with DIVAServices is performed, what routes are available in general and how to interact with DIVAServices.
## Introduction
DIVAServices is a RESTFul Web Service, this means all communcation is performed using standard HTTP request (in our case mainly GET and POST requests).

If you are only interested in a technical overview of the available routes you can access the [OpenAPI](https://www.openapis.org/) configuration file available here: [swagger.json](https://github.com/lunactic/DIVAServices/blob/release-1.1/conf/swagger.json).
For a visualization of the OpenAPI documentation please use the [SwaggerUI](http://petstore.swagger.io/) and "Explore" the raw content of of the [swagger.json](https://raw.githubusercontent.com/lunactic/DIVAServices/release-1.1/conf/swagger.json) file

In the following subchapters we explain the different default routes that are available.

### Root information
**/**

Provides an overview of all available methods. The entries follow the following JSON-Schema: [conf/schemas/generalAlgorithmSchema.json](https://github.com/lunactic/DIVAServices/blob/release-1.1/conf/schemas/generalAlgorithmSchema.json)

**Example Response**
``` JSON
[
  {
    "name": "Text Block Extraction",
    "description": "Text block extraction method",
    "type": "layout analysis",
    "url": "http://divaservices.unifr.ch/extraction/textblock"
  },
  {
    "name": "Multi Scale Interest Point Detection",
    "description": "Multi scale interest point detectors based on Gaussian scale space",
    "type": "interest points",
    "url": "http://divaservices.unifr.ch/ipd/multiscale"
  }
]
```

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
Provides a list of all results that have been computed on an image.

**Example Response**
``` JSON
[
  {
    "resultLink": "http://192.168.56.101:8080/images/sweetusefulkilldeer/binarizationkrakenbinarization1_0/input0.json",
    "method": "binarizationkrakenbinarization1",
    "collectionName": "sweetusefulkilldeer",
    "parameters": "323217f643c3e3f1fe7532e72ac01bb0748c97be"
  },
  {
    "resultLink": "http://192.168.56.101:8080/images/sweetusefulkilldeer/binarizationotsubinarization1_0/input0.json",
    "method": "binarizationotsubinarization1",
    "collectionName": "sweetusefulkilldeer",
    "parameters": "323217f643c3e3f1fe7532e72ac01bb0748c97be"
  }
]
```


### Retrieving results
#### /collectionResultUrl
The url for the collection result is built the following:

``http://$BASE_URL$/images/$COLLECTION_NAME$/$METHOD_NAME$_$EXECUTION_NUMBER$/result.json``

where:
 - ``$BASE_URL$``: is the base url of the server (e.g. divaservices.unifr.ch)
 - ``$COLLECTION_NAME$``: is the name of the collection
 - ``$METHOD_NAME$``: is the internal name of the method
 - ``$EXECUTION_NUMBER$``: is a running execution number

The response contains the URLs to all existing result files of the computed results on the individual input files.

**Example Response**
``` JSON
{
        "results": [
                {
                        "md5": "c82dbc39d70b495d33ac6546c0551e8a",
                        "resultLink": "http://192.168.56.101:8080/images/sweetusefulkilldeer/binarizationkrakenbinarization1_0/input0.json"
                }
        ],
        "collection": "sweetusefulkilldeer",
        "resultLink": "http://192.168.56.101:8080/images/sweetusefulkilldeer/binarizationkrakenbinarization1_0/result.json",
        "status": "done"
}
```

#### /detailResultUrl
To retrieve the actual results of a computed input image or on input data follow the ``resultLink```URL retrieved from either the collection results or the response from a POST request (see [Performing a POST request](#execution))
The content of  follows the following JSON-Schema: [responseSchema.json](https://github.com/lunactic/DIVAServices/blob/release-1.1/conf/schemas/responseSchema.json)

The URL to retrieve a detailed result has the following scheme: ``http://$BASE_URL$/images/$COLLECTION_NAME$/$METHOD_NAME$_$EXECUTION_NUMBER$/$IMAGE_NAME$.json ``

where:
 - ``$BASE_URL$``: is the base url of the server (e.g. divaservices.unifr.ch)
 - ``$COLLECTION_NAME$``: is the name of the collection
 - ``$METHOD_NAME$``: is the internal name of the method
 - ``$EXECUTION_NUMBER$``: is a running execution number
 - ``$IMAGE_NAME$``: is the filename of the image on DIVAServices

**Example Response**
```` JSON 
{
  "output": [
    {
      "file": {
        "mime-type": "image/png",
        "name": "krakenBinaryImage",
        "options": {
          "type": "bw",
          "visualization": true
        },
        "url": "http://192.168.56.101:8080/images/sweetusefulkilldeer/binarizationkrakenbinarization1_0/krakenBinaryImage_0.png"
      }
    }
  ],
  "status": "done",
  "inputImage": "http://192.168.56.101:8080/images/sweetusefulkilldeer/original/input0.png",
  "resultLink": "http://192.168.56.101:8080/images/sweetusefulkilldeer/binarizationkrakenbinarization1_0/input0.json",
  "collectionName": "sweetusefulkilldeer",
  "resultZipLink": "http://192.168.56.101:8080/collection/sweetusefulkilldeer/binarizationkrakenbinarization1_0"
}
````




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

### <a name="execution"> Performing a POST request

### Getting the results