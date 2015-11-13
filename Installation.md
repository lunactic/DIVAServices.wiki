# Installation

1. Checkout the repository.
2. Install the mandatory dependencies:
  * [Node.js](https://docs.npmjs.com/getting-started/installing-node) (in a version >= 5.0) and update npm

  using npm install the following packages globally

  * [CoffeeScript](http://coffeescript.org/) ``npm install -g coffee-script``
  * [forever](https://github.com/foreverjs/forever) ``npm install -g forever``

3. in the root folder execute the command 
  ````bash
  $ npm install
  ````
  This will install all other necessary dependencies automatically.

4. create the folder 'logs' in the main directory.

# Configuration
Copy the folder ``conf/json`` to another folder on the harddrive. This folder contains all method specific configurations (for more information see: LINK)

Open the the file ``conf/server.dev.conf`` or ``conf/server.prod.conf`` (wheter you want configure the production or development environment)

Change the following parameters:
 * ``server/rootUrl`` the base URL of your webserver
 * ``paths/imageRootPath`` the base location where the images will be stored.
 * ``paths/matlabPath`` path to the local matlab executable (if needed by a method)
 * ``paths/matlabScriptsPath`` path the the location of matlab files
 * ``paths/jsonPath`` path to the JSON information files
 * ``paths/ocropyLanguageModelPath`` path to the location of the ocropy language models (if installed)
 * ``paths/statisticsFile`` path to the statistics file
 * ``paths/noisingXmlPath`` path to the noising xml file (if installed)



# 