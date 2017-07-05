# Server and over the air updates 
(Pro version only)

## Overview
The GameDB (Pro) plugin provides functionality for uploading and downloading a gameDB to/from a server. Effectively allowing over the air updates of your data without the need to republish or resubmit your app before getting an update out to users. 

Included in the plugin is a server written in Golang that interfaces with AWS and S3/DynamoDB to manage the updates and the uploaded files. This server can be used as is or is provided as an example for writing your own or integrating it with other infrastructure. 

The plugin also contains high level helper functions to retrieve the data but also provides APIs for doing most of the separate tasks yourself if custom integration with your app is required.

The data uploaded and downloaded from the server is both compressed and encrypted (more info HERE) and is only a diff between a base version of the data and the current revision meaning it is as small and efficient as possible. The diff format is that defined by the JSON Patch format <http://jsonpatch.com/>.

## Setup
### Server
The provided server is easily built and deployed as it comes with build scripts and a docker file. Extra work will be required to integrate it with pre-existing infrastructure but deployment won't be covered here, though I can be contacted to discuss options of providing support to help you deploy the server (This will be charged extra to the price of the plugin)



### GameDB Plugin