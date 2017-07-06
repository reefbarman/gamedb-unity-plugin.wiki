# WIP: Server and over the air updates 
(Pro version only)

## Overview
The GameDB (Pro) plugin provides functionality for uploading and downloading a gameDB to/from a server. Effectively allowing over the air updates of your data without the need to republish or resubmit your app before getting an update out to users. 

Included in the plugin is a server written in Golang that interfaces with AWS and S3/DynamoDB to manage the updates and the uploaded files. This server can be used as is or is provided as an example for writing your own or integrating it with other infrastructure. 

The plugin also contains high level helper functions to retrieve the data but also provides APIs for doing most of the separate tasks yourself if custom integration with your app is required.

The data uploaded and downloaded from the server is both compressed and encrypted (more info HERE) and is only a diff between a base version of the data and the current revision meaning it is as small and efficient as possible. The diff format is that defined by the JSON Patch format <http://jsonpatch.com/>.

## Setup
### Server
The provided server is easily built and deployed as it comes with build scripts and a docker file. Extra work will be required to integrate it with pre-existing infrastructure but deployment won't be covered here, though I can be contacted to discuss options of providing support to help you deploy the server (This will be charged extra to the price of the plugin)

The server was built using golang version go1.8.3. While earlier or later versions are likely to work just fine, I suggest you use the recommended version to avoid any issues.

Some prerequisite software will need to be installed:

* golang 1.8.3 <https://golang.org/dl/>
* glide <https://github.com/Masterminds/glide>
* docker <https://www.docker.com/>

Within the _Assets/Plugin/GameDBLibary_ folder is a _server.zip_ that you should extract to your go workspace <https://golang.org/doc/install>.

You will then need to in the root of the server directory run the command `glide install` this will download and install all the required dependencies for the server. 

After this has been completed you can proceed to build the server by running `./build.sh`. This will compile the executable and build a docker image ready to deploy or test.

**TODO DYNAMO DB TABLE SETTINGS**

Before testing the server a configuration file needs to be defined see configuration section below **TODO**

Once you have a _conf.yaml_ that suits your needs then you can start the docker container for testing by running `docker run --v ./conf.yaml:/app/conf.yaml **TODO GET ACTUAL COMMAND**`

### GameDB Plugin