## TL;DR
The AV API makes decisions based on a user-provided JSON payload and information in a database to set devices to a desired state.

## Logical Flow
There are 6 properties of rooms that can be changed via the API:

1. Video Input
1. Audio Input
1. Display Blanked
1. Volume
1. Device Muted
1. Power

> We can set the audio/video input on a room wide basis, but these are functionally aliases to set audio and video input for each individual `audioOut` and `videoOut` device in the room.

The API checks the [PUT body](https://github.com/byuoitav/av-api/wiki/PUT-Body-Definition) for which attributes were passed in, and, upon presence of an attribute, the API runs through the logic defined below for each property involved to set the properties of the devices to the desired state.

For our purposes, let's examine the process necessary for changing a video input. The required payload to change the video input is (at minimum):
```
{
  "currentVideoInput": "name"
}
```

For more granular control, the PUT body can define inputs on a display-by-display basis:
```
{
  "displays" :[{
    "name": "device1",
    "input": "inputDevice1"
    }]
}
```

The two may be mixed, with the `input` defined in the devices array overriding the `currentVideoInput` field for the devices defined. The following would result in `display3` being set to `roku`, with *all other displays* being set to `cp1`:
```
{
  "currentVideoInput": "cp1",
  "displays" :[{
    "name": "display3",
    "input": "roku"
  }]
}
```

Upon receiving a PUT payload, the API needs to validate the requested state and issue a command to the devices specified to set the state. As display devices traditionally set their input based on physical ports (`hdmi1`, `hdmi2`, `HDBaseT`, etc.) rather than by what device is plugged into that port (computer, Blu-ray, Roku, etc.) the API needs to retrieve the following information from the database before acting.

What command to issue:
- DeviceIP
- Port for the device to change input to

Where to issue the command to:
- Microservice to communicate with the devices
- Endpoint on the relevant microservice to call

The steps vary slightly between setting an input for individual devices and the room as a whole, and both flows of logic will be represented here.

For each display specified in the retrieved `displays` array, the API then does the following:

1. Validate that the name specified corresponds to a device in the room with the `videoOut` role.
1. Validate that the input specified corresponds to the name/type of a device in the room with the `videoIn` role.
1. Retrieve display information. From the display information that is returned, we care about the following two fields:
  * IPAddress
  * Port Configuration (What devices are plugged into which port)
1. Validate that the input specified is plugged into the display. Retrieve the port name.  
1. Retrieve the information associated with the `changeInput` command for the device. Included in this will be the following information:
  * Microservice Address
  * Microservice Endpoint
    * By convention the endpoint associated with the `changeInput` command will have two parameters:
      * `address`
      * `port`
  * If the command is enabled.
1. Validate that the command is enabled.  
1. Replace the `address` and `port` URL parameters in the endpoint with the values retrieved earlier.
1. Send a GET request to the address defined by the concatenation of the microservice and endpoint.
1. Confirm command success.

## Set Video Input for All Devices
1. Validate that input specified in `currentVideoInput` corresponds to the name/type of a device in the room with the `videoIn` role.
1. Retrieve all devices and their information in the room with the `videoOut` role.
1. For each device specified go through steps 3-9 specified above.
