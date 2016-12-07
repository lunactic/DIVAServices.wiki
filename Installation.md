# Installation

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

### services.json 
In your new copy of the ``conf/json`` folder open the ``services.json`` file.
In there you find example configurations. Here follows an explanation of all parameters:
 * ``service``: the name of the service
 * ``path``: path under which this services is accessible (this will lead to http://rootUrl/path)
 * ``executablePath``: path to the executable
 * ``programType``: the type of the program
 * ``allowParallel``: boolean indicating wheter or not two instances of the application can run at the same time on the same image
 * ``output``: specifiyng how the output will be produced (currently supported is **console**, or **file**
 * ``parameters``: a list of neccessary parameter names. There is a list of reserved words here which can be used to access different fixed information:
  * ``matlabPath``: Path to the matlab installation
  * ``matlabScriptPath``: Path to the matlab scripts
  * ``inputFileExtension``: file extension of the input image
  * ``inputImage``: path to the input image
  * ``inputImageUrl``: URL of the input image
  * ``imageRootPath``: Root path of the images
  * ``outputFolder``: Output folder for results (the folder in which the input image is saved)
  * ``ocropyLanguageModelsPath``: Path to the ocropy language models
  * ``resultFile``: Path to where the result file should be saved (if output == file)
  * ``outputImage``: Filename for the computed result image

For each method that should be available create a JSON-object in the services array.

### info.json file for the method
For each method a info.json file needs to be created. Each such ``info.json`` file needs to be located at the following path: ``jsonPath/path/info.json`` where ``jsonPath`` is the path as defined in ``conf/server.xxx.json``and ``path`` as defined for the specific method in the ``services.json``.
Such an ``info.json`` file contains three main blocks:
#### Description
Contains basic information about the method such as ``name``, and ``description``. In the ``info`` object the following information can further be added:
 * ``author``: Author of the method
 * ``email``: E-Mail Address of the author
 * ``DOI`` : [DOI](https://www.doi.org/) of a research paper further explaining the method
 * ``works on``: Short explanation, giving information on which images the method can be applied to.

#### Input
Contains information about all the required parameters. An input can be one of the following types: 
 * ``select``: requiring the selection of on of the provided ``values``
 * ``number``: specifying a number parameter. Can be further described using the ``min``, ``max``, ``steps``, and ``default`` field of the ``options`` object.
 * ``string``: specifying a string parameter.
 
### Example
Should provide an input/output example.

## Installation using DIVAServices-Management