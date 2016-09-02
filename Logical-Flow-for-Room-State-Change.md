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
  "currentVideoInput": "cp1"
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
>Note: It may be useful to reference the [AV API configuration database schema](https://raw.githubusercontent.com/byuoitav/configuration-database-microservice/master/schema.png) while reviewing this section.

Upon receiving a PUT payload, the API validates that it has received a well-formed state change request and verifies that the requested state change for the given device(s) is possible. It then issues a command to the device(s) specified to set the state. 

In order to carry out the state change, the API needs to obtain the following information for each device:
- the `address` of the display device
- The display's `port` connected to the input device, where `port` is the physical port on the display device (display devices don't know what input device is connected on a given port, they only know a list of ports and which is selected)
- The `microservice` that communicates with the given display device
- The `endpoint` on the relevant microservice to call

:


#### For each display that needs to change input, the API then does the following:
1. Validate that the display name specified (e.g. `display1`) corresponds to one or more devices in the room with the `videoOut` role.
1. Validate that the input specified (e.g. `roku`) corresponds to the name of one and only one device in the room with the `videoIn` role. All device names within room scope are unique.
1. Retrieve the following information for each display obtained in the previous step:
  * IPAddress
  * Port Configuration (What devices are plugged into which port)
1. Validate that the requested input device is connected to one of the display's ports; retrieve the port name.  
1. Retrieve the following information associated with the `changeInput` command for the device:
  * If the command is enabled.
  * Microservice Address
  * Microservice Endpoint
    * By convention the endpoint associated with the `changeInput` command will have two parameters:
      * `address`
      * `port`
1. Validate that the command is enabled.  
1. Form a URL with the Microservice address, device `address` and `port` parameters. (e.g. `https://myservice.byu.edu/10.66.9.14/input/hdmi1`
1. Send a GET request to the address defined by the concatenation of the `microservice` and `endpoint`.
1. Confirm command success.

#### Set Video Input for All Devices
1. Validate that input specified in `currentVideoInput` corresponds to the name of one and only one device in the room with the `videoIn` role. All device names within room scope are unique.
1. Retrieve all devices and their information in the room with the `videoOut` role.
1. For each device retrieved in the previous step go through steps 3-9 specified above.
