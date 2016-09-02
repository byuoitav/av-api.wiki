## TL;DR
The AV API makes decisions based on a user-provided JSON payload and information in a database to set devices to a desired state.

## Logical Flow
There are 6 properties of rooms that can be changed via the API:

1. Video Input
1. Audio Input
1. Display Blanked
1. Volume
1. Audio Muted
1. Power

> We can set a given audio or video input on a room wide basis, which is in effect setting the given audio or video input on each individual `audioOut` or `videoOut` device in the room.

For each attribute present in the [PUT body](https://github.com/byuoitav/av-api/wiki/PUT-Body-Definition), the API executes the logic defined below to set the properties of the devices to the desired state.

For our purposes, let's examine the process necessary for changing a video input. The required payload to change the video input is (at minimum):
```
{
  "currentVideoInput": "name"
}
```

Note that because a display was not specified, such a directive will be applied to all display devices in the room. For more granular control, the PUT body can define inputs on a per display basis:
```
{
  "displays" :[{
    "name": "device1",
    "input": "inputDevice1"
    }]
}
```

It is also possible to combine both approaches: define an input for all displays in the room, then explicitly specify input(s) for one or more device(s) in the room. In the following example all displays in the room are set to `cp1', and then we override this setting for a specific device by specifying input `roku` for `display3`:
```
{
  "currentVideoInput": "cp1",
  "displays" :[{
    "name": "display3",
    "input": "roku"
  }]
}
```

### Steps
Upon receiving a PUT payload, the API needs to validate the requested state and issue a command to the devices specified to set the state. As display devices traditionally set their input based on physical ports (`hdmi1`, `hdmi2`, `HDBaseT`, etc.) rather than by what device is plugged into that port (computer, Blu-ray, Roku, etc.) the API needs to retrieve the following information from the database before acting.

What command to issue:
- The `deviceIP`
- The `port` for the device to change input to

Where to issue the command to:
- The `microservice` to communicate with the devices
- The `endpoint` on the relevant microservice to call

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
1. Send a GET request to the address defined by the concatenation of the `microservice` and `endpoint`.
1. Confirm command success.

## Set Video Input for All Devices
1. Validate that input specified in `currentVideoInput` corresponds to the name/type of a device in the room with the `videoIn` role.
1. Retrieve all devices and their information in the room with the `videoOut` role.
1. For each device specified go through steps 3-9 specified above.
