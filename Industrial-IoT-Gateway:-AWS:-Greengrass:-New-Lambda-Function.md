# Table of Contents
- [Introduction](#Introduction)
- [Preparation](#Preparation)
  - [Greengrass SDK](Greengrass-SDK)
  - [Install Python3 pip](Install-Python3-pip)
  - [Add main code](Add-main-code)
  - [Final folder](Final-folder)
  - [Adding libraries](Adding-libraries)

# Introduction
We are assuming that you have already a running Greengrass Core (GGC) device with, probably, the Greengrass_HelloWorld Lambda function publishing on the hello/world topic within the AWS IoT. In this tutorial, we are going through on how to set up a new lambda function and deploy it to your GGC, and also how to update it when needed.

As this is a beginner's guide, let's just stick with the basics, and upload our on lambda function just adding some minor changes to make it funnier. 

**:warning: IMPORTANT:** We are going to use python, but most of these steps will be the same.

# Preparation
Create a separate folder to download and execute the next steps. Let's call it `new-lambda`

## Greengrass SDK
To run our project, we are going to need to add the Greengrass SDK to our code. [Here](https://docs.aws.amazon.com/greengrass/latest/developerguide/lambda-functions.html#lambda-sdks-core) you can find the download link to the most recent version and also different programming lenguages. Also, check the list below to know some of the reasons to use Greengrass SDK.

[AWS IoT Greengrass Core SDK](https://docs.aws.amazon.com/greengrass/latest/developerguide/lambda-functions.html#lambda-sdks-core)
- Enables local Lambda functions to interact with the core to:
- Exchange MQTT messages with AWS IoT Core.
- Exchange MQTT messages with connectors, devices, and other Lambda functions in the Greengrass group.
- Interact with the local shadow service.
- Invoke other local Lambda functions.
- Access secret resources.
- Interact with stream manager.

After downloading it, unzip and copy the folder to the `new-lambda` folder.

## Install Python3 pip
Check if it is installed 
```bash
$ pip3 --version
```
and install it if not
```bash
$ apt install python3-pip
```

## Add main code
Create a file named `main.py` and add the code below that is basically the `greengrassHelloWorld.py` with some modifications so we can go through a few more steps.
```Python
#
# Copyright 2010-2019 Amazon.com, Inc. or its affiliates. All Rights Reserved.
#
# greengrassHelloWorld.py
# Demonstrates a simple publish to a topic using Greengrass core sdk
# This lambda function will retrieve underlying platform information and send
# a hello world message along with the platform information to the topic
# 'hello/world'. The function will sleep for five seconds, then repeat.
# Since the function is long-lived it will run forever when deployed to a
# Greengrass core.  The handler will NOT be invoked in our example since
# the we are executing an infinite loop.

import logging
import platform
import sys
from threading import Timer

import greengrasssdk

from digi.xbee.devices import DigiMeshDevice, XBee64BitAddress, RemoteXBeeDevice # ADDED 

# Setup logging to stdout
logger = logging.getLogger(__name__)
logging.basicConfig(stream=sys.stdout, level=logging.DEBUG)

# Creating a greengrass core sdk client
client = greengrasssdk.client("iot-data")

# Retrieving platform information to send from the Lambda function - Greengrass_HelloWorld_9nR6Q
my_platform = platform.platform()


# When deployed to a Greengrass core, this code will be executed immediately
# as a long-lived lambda function.  The code will enter the infinite while
# loop below.
# If you execute a 'test' on the Lambda Console, this test will fail by
# hitting the execution timeout of three seconds.  This is expected as
# this function never returns a result.


def greengrass_hello_world_run():
    try:
        if not my_platform:
            client.publish(
                topic="hello/world", queueFullPolicy="AllOrException", payload="Hello world! Sent from the Lambda function - Greengrass_HelloWorld_TestingGateway."
            )
        else:
            client.publish(
                topic="hello/world",
                queueFullPolicy="AllOrException",
                payload="Hello world! Sent from FTTech Pi Gateway - " "the Lambda function - Greengrass_HelloWorld_TestingGateway running on platform: {}".format(my_platform),
            )
    except Exception as e:
        logger.error("Failed to publish message: " + repr(e))

    # Asynchronously schedule this function to be run again in 5 seconds
    Timer(5, greengrass_hello_world_run).start()


# Start executing the function above
greengrass_hello_world_run()


# This is a dummy handler and will not be invoked
# Instead the code above will be executed in an infinite loop for our example
def function_handler(event, context):
    return
```

## Adding libraries
As you probably noticed, we imported the digi-xbee library on the main code, though we did not use it, you will need to have it. As most of your lambdas, when running on GGC devices, will use containers, you will need to somehow have this lib at your folder.  

1. Create a `requirementst.txt` file with everything you added to it, in this case, just write `digi-xbee`.  

2. Follow [these steps](https://docs.aws.amazon.com/lambda/latest/dg/python-package.html#python-package-venv) on how to use python3 native v-env (recommended) or virtualenv to install dependencies for your function.

## Final folder
Your current folder structure should look like this: