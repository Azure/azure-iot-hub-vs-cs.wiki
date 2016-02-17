# Get started with Azure IoT Hub and Visual Studio connected services (C#)

**Congratulations on setting up an IoT Hub and connecting your device using Visual Studio Connected Services!**

Now that you have connected your device to an IoT Hub, you're ready to start enjoying the flow of data and control of your device through Azure IoT Hub.

## Changes In Your Visual Studio Project

A new file `AzureIoTHub.cs` has been added to your Visual Studio project. This file contains the boiler-plate code that you can immediately invoke in your application.

## Using the `AzureIoTHub` class

The `AzureIoTHub` class contains two methods that you can start using right away from your own classes:

- A method to send messages to the IoT Hub - `SendDeviceToCloudMessageAsync()`
- A method to start listening to messages from the IoT Hub - `ReceiveCloudToDeviceMessageAsync()`

You can call these methods from elsewhere in your project.

## Protect Your Connection Details!

For your convenience, the Azure IoT Hub Connected Service has inserted the `deviceConnectionString` variable that contains the access key required to connect to your instance of IoT Hub on behalf of the chosen device. Keep in mind that anyone who comes into the possession of this information will be able to send and receive messages on behalf of that device. Therefore, it is recommended that you remove this string from the source code before committing your code into a source control. Consider storing it in a configuration file, an environment variable, or other solutions.

## Verifying Connectivity and Messages

In order to verify your devices connectivity, you can use a tool called _IoT-Hub Explorer_. This is a cross-platform CLI tool based on Node.js. If Node.js is not installed on your system you should install it now https://nodejs.org/en/download/.

Then, get the tool via npm:
> npm install -g iothub-explorer@latest

The IoT-Hub Explorer tool needs the connection string to connect to your instance of the Azure IoT Hub. The Azure IoT Hub Connected Services has already generated the full command line string for monitoring messages sent to your instance of IoT Hub. You can find it at the beginning of the generated `AzureIoTHub.cs` file:

    //
    // To monitor messages sent to device "test" use iothub-explorer as follows:
    //    iothub-explorer <connection string> monitor-events "test"
    //

Now paste that string into your command line. You will see a message that says events from your device are being monitored. Now run your application. You should see an event received in the console.

To learn about the additional capabilities of the IoT Hub Explorer, refere to this article: https://github.com/Azure/azure-iot-sdks/blob/master/tools/iothub-explorer/readme.md

## Further Reading

You can find out more about IoT Hub here:

* Azure IoT developer center: http://aka.ms/iothubgetstartedVSCS
* Design your IoT Hub solution: https://azure.microsoft.com/en-us/documentation/articles/iot-hub-guidance/