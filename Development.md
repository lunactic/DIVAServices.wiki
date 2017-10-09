# Developping DIVAServices

This section describes the setup one has to take in order to start developping on DIVAServices.

## Clone Code
The easiest way for gainin access to the code is to create a fork of the existing repository and start working in there. This ensures, that you can keep track of specific changes that only you would like to have.

In order to propose changes to be merged into the main repository, create a Pull Request with your changes. A Pull Request should always only include one single feature (which might include multiple commits).

## Start the environment
The development branch of DIVAServices contains a Dockerfile as well as a docker-compose.yaml in order to build a docker image to start the development server.

### Local installation needed
For now the local client needs to have the following tools installed: 

- docker 
- docker-compose
- nodeJs (v8.4.0)
- Typescript (v2.5.3)

If you want to make use of the Common Worflow Language support, the client your docker instance runs on needs to have an installation of the [cwltool](https://github.com/lunactic/cwltool)

### Setting up the local server
1. Create a file name `.env` in the root directory of DIVAServices and add the following values:

    ```
    NODE_ENV=dev
    DOCKERIP=DOCKER_IP
    DOCKERPORT=DOCKER_PORT
    ROOTIP=EXPOSED_DIVASERVICES_IP
    SSHUSER=DOCKER_SSH_USER
    SSHPASS=DOCKER_SSH_PASS
    ```

    `DOCKERIP` refers to the ip address of your docker server

    `DOCKERPORT` refers to the port for the docker remote API: [SetUp Instructions](https://gist.github.com/kekru/b9e4da822514df93e6fdf2f7d3d90d8a)

    `ROOTIP` refers to the exposed IP Address for DIVAServices (eg. 192.168.1.1:8080)

    `SSHUSER` an SSH login user for the computer that docker runs on (needed if cwl support wanted)

    `SSHPASS` an SSH login password for the computer that docker runs on (needed if cwl support wanted)

2. In the `docker-compose.yaml` change the following value:
    - `/divadata/data/:/data` change the first part to where you want to persitantly store the data DIVAServices creates.

3. In the `package.json` change the following values:
    - In `scripts:docker-debug` change the parameters to the same values as in the `.env` file. 

### Changing values in the server.dev.json
Open the `conf/server.dev.json` file and change the following values:

- `server:cwlSupport` to `true` or `false` wheter or not Common Workflow Support should be enabled
- `server:managementWhitelistIp` add ip-addresses that should have access to the management routes
- `paths:xxx` should not be changed if the mapping in the `docker-compose.yaml` file is correct

### Creating the development Server
The next step is to run the command

`docker-compose build` from a command line. This will create the docker image needed for running the development server.

This command should finish with the following message:

`Successfully tagged divaservices_web:latest`

### Starting the development Server

To start the development server run `docker-compose up` this will start up the development server.

To attach the Visual Studio Code debugger to this instance use the following `launch.json` settings:

``` JSON
        {
            "type": "node",
            "request": "attach",
            "name": "Attach to Docker",
            "protocol": "inspector",
            "port": 9929,
            "restart": true,
            "localRoot": "${workspaceRoot}",
            "remoteRoot": "/code",
            "outFiles": [
                "${workspaceRoot}/**/*.js"
            ]
        }
```

If Visual Studio Code is set up to compile the code automatically on changes, the development server will automatically restart and reattach the debugger.