Installing DIVAServices is possible in two ways: Docker or Local
The Docker installation is for sure the easier one to perform but is not fully tested yet.

# Docker Installation
This will install DIVAServices within a docker container
For detailed instructions see also the [Developemnt Instructions](https://github.com/lunactic/DIVAServices/wiki/Development)

1. Checkout the repository
1. Install Docker
1. Change the values in the `docker-compose.yaml` file 
1. Change `command` in the `docker-compose.yaml` file to `npm run start`
1. Create a `.env` file with the appropriate values
1. Change the values in the `server.dev.json` file
1. Build the Docker Container run `docker-compose build`
1. Start the Container with `docker-compose up`


# Local Installation
This will install DIVAServices without docker

1. Checkout the repository.
2. Install the mandatory dependencies:
  * [Node.js](https://docs.npmjs.com/getting-started/installing-node) (in a version >= 6.9) and update npm

  using npm install the following packages globally

  * [TypeScript](https://www.typescriptlang.org/) ``npm install -g typescript``

3. in the root folder execute the command 
  ````bash
  $ npm install
  ````
  This will install all other necessary dependencies automatically.

4. create the folder 'logs' in the main directory.

# Configuration
Open the the file ``conf/server.dev.conf`` or ``conf/server.prod.conf`` (wheter you want configure the production or development environment)

Change the following parameters:
 * ``server:rootUrl`` the base URL of your webserver (e.g. http://divaservices.unifr.ch)
 * ``paths:imageRootPath`` the base location where the images will be stored.
 * ``paths:dataRootPath`` the base location where other data will be stored.
 * ``paths:matlabPath`` path to the local matlab executable (if needed by a method)
 * ``paths:matlabScriptsPath`` path the the location of matlab files
 * ``paths:jsonPath`` path to the JSON information files
 * ``paths:statisticsFile`` path to the statistics file
 * ``paths:imageInfoFile`` path to the json file that stores all image information
 * ``paths:rootInfoFile`` path to the json file that stores all basic route information
 * ``paths:swaggerFile`` path to the openAPI/swagger JSON file.
 * ``paths:executablePath`` path where all the executables are stored

# Configure available methods

## Manual Configuration
This section covers what needs to be done configure the methods that should be available on DIVAServices. The current version of DIVAServices supports the following executable types:
 * java
 * coffee-script
 * bash-scripts
 * compiled matlab code

 In the case of local execusions the necessary 

### services.json 
In your new copy of the ``conf/json`` folder open the ``services.json`` file.
In there you find example configurations. Here follows an explanation of all parameters:
 * ``service``: the name of the service
 * ``identifier``: a unique identifier for this method
 * ``path``: path under which this services is accessible (this will lead to http://rootUrl/path)
 * ``executablePath``: path to the executable
 * ``executableType``: the type of the program
 * ``allowParallel``: boolean indicating wheter or not two instances of the application can run at the same time on the same image
 * ``output``: specifiyng how the output will be produced (currently supported is **console**, or **file**
 * ``execute``: specifying how the method will be executed (currently supported are: ["docker", "remote", "local"])
 * ``parameters``: a list of neccessary parameter names. There is a list of reserved words here which can be used to access different fixed information (parameters in italic are system wide reserved words but can't be used as parameter):
  * ``inputImage``: path to the input image
  * ``inputFolder`` path to the input folder
  * ``inputImageUrl``: URL of the input image
  * ``outputImage``: Filename for the computed result image
  * ``resultFile``: Path to where the result file should be saved (if output == file)
  * *``imageRootPath``*: Root path of the images
  * ``host``: root url of the DIVAServices instance 
  * ``inputFileExtension``: file extension of the input image
  * ``outputFolder``: Output folder for results (the folder in which the input image is saved)
  * ``highlighter``: Specifying that the method requires a marked region on the input image
  * ``mcr2014b``: Parameter needed for running compiled matlab code
  * ``inputFile``: Path to additional input files
  
For each method that should be available create a JSON-object in the services array.

**Example**
Following is an example of a complete entry in the services array:

``` JSON
{
			"service": "textlineseamcarvingtextlineextraction1",
			"identifier": "df0c176aa096fd836ebc66b3649bdeb58cb0cdc2",
			"path": "/textline/seamcarvingtextlineextraction/1",
			"executablePath": "/data/executables/textline/seamcarvingtextlineextraction/1/run_run_text_line_extraction_single.sh",
			"allowParallel": true,
			"output": "file",
			"execute": "docker",
			"executableType": "matlab",
			"image_name": "textlineseam_carving_textline_extraction",
			"parameters": [
				{
					"mcr2014b": "mcr2014b"
				},
				{
					"inputImage": "inputImage"
				},
				{
					"outputFolder": "outputFolder"
				},
				{
					"inputFileExtension": "inputFileExtension"
				},
				{
					"resultFile": "resultFile"
				},
				{
					"smooth": "number"
				},
				{
					"slices": "number"
				},
				{
					"sigma": "number"
				},
				{
					"highlighter": "highlighter"
				}
			],
			"remotePaths": [],
			"status": {
				"statusCode": 200,
				"statusMessage": "Method is available"
			},
			"statistics": {
				"runtime": -1,
				"executions": 0
			},
			"exceptions": []
		}
```

### info.json file for the method
For each method a info.json file needs to be created. Each such ``info.json`` file needs to be located at the following path: ``jsonPath/path/info.json`` where ``jsonPath`` is the path as defined in ``conf/server.xxx.json``and ``path`` as defined for the specific method in the ``services.json``.
The JSON-Schema for the content of this file is available here: [detailsAlgorithmSchema](https://github.com/lunactic/DIVAServices/blob/release-1.1/conf/schemas/detailsAlgorithmSchema.json)

Such an ``info.json`` file contains three main blocks:
#### Description
Contains basic information about the method in the ``general`` object:
 * ``name``: The name of the method
 * ``description``: Additional description of the method
 * ``author``: Author of the method
 * ``affiliation``: Affiliation of the author
 * ``email``: E-Mail Address of the author
 * ``DOI`` : [DOI](https://www.doi.org/) of a research paper further explaining the method
 * ``license``: License of the method
 * ``type``: The type of the method (e.g binarization, textline)
 * ``works on``: Short explanation, giving information on which images the method can be applied to.

#### Input
Contains information about all the required parameters. An input can be one of the following type:
 * ``select``: Providing an array of values of which one can be selected.
 * ``number``: Specifying a number parameter. Can be further described using the ``min``, ``max``, ``steps``, and ``default`` field of the ``options`` object.
 * ``string``: Specifying a string parameter.
 * ``highlighter``: Specifying a required selection on the input image

The property ``userdefined`` indicates wheter this parameter can be set from an external input or if it is provided by the system.
 
### Example
Should provide an input/output example.

## Installation using DIVAServices-Management
As a second option, methods can be installed using *DIVAServices-Management*. 
**Note:** This will only work in combination with a Docker setup, as *DIVAServices-Management* creates Docker images from the provided methods.

For details please refer to the *DIVAServices-Management* documentation available at: [DIVAServices-Management](https://github.com/lunactic/DIVAServices-Management)

# First Run
If everything is configured the following commad can be run from the root folder of the project:

``./scripts/startup.dev.server`` or ``./scripts/startup.prod.server``

If everything works fine the console should print the following statement:

``2016-12-09 14:42:17.888] [INFO] server - server started [www]``