## TL;DR
The AV API makes decisions based on a user-provided JSON payload and information in a database to set devices to a desired state.

## PUT Definition
An HTTP PUT to a rooms endpoint (see below for example) which has the `building`, and `room` as URL parameters also contains a JSON payload with one or more of the following options:  

- `currentVideoInput`: The desired video input (source) for all video output devices in the room.
- `currentAudioInput`: The desired  audio input (source) for all audio output devices in the room.
  - `displays`: An array of display (video output) devices with desired state defined in the provided values.
    - `name`: **Required** The name of the device. (D1, CP1, roku, etc.) This can also be the device type (TV, Projector, etc.).
    - `power`: The desired power state of the device.
    - `blanked`: true/false blank the display.
    - `input`: The desired video input for the device. This will override the room defined currentVideoInput.
  - `audioDevices`: an array of audio devices (Audio output) with desired state defined in the provided values.
    - `name`: **Required** The name of the device. (D1, CP1, roku, etc.) This can
    also be the device type (TV, Projector, etc.).
    - `power`: The desired power state of the device.
    - `input`: The desired video input for the device. This will override the room
    defined currentVideoInput.
    - `muted`: A boolean representing whether or not audio is muted.
    - `volume`: A numeric value defining the desired percentage of volume output (0-100).

Example PUT URL:
```
https://[serviceHostname]/buildings/ITB/rooms/1100A
```

Example PUT body (not all fields are required):  
```
{
  "displays": [{
    "name": "display3",
    "input": "input2",
    "blanked": true,
    "power": "on"
  }],
  "audioDevices": [{
    "name": "display3",
    "input": "input2",
    "muted": true,
    "volume": 50,
    "power": "on"
  }],
  "currentVideoInput": "cp1",
  "currentAudioInput": "roku"
}
```

Note that a device can exist both in the `displays` and the `audioDevices` arrays, as those are *logical* distinctions and there are devices that fill both logical roles (e.g. a television).

## PUT Value to Room Property Mapping
|PUT Body Field|Room Properties|
|---|---|
|`currentVideoInput`|`videoInput` (for all devices with the *videoOut* role in room)|
|`currentAudioInput`|`audioInput` (for all devices with the *audioOut* role in room)|
|`display`/`power`|`power`|
|`display`/`input`|`videoInput`|
|`display`/`blanked`|`displayBlanked`|
|`audioDevice`/`power`|`power`|
|`audioDevice`/`volume`|`volume`|
|`audioDevice`/`muted`|`deviceMuted`|

## Logical Flow of API
### Overview
There are 6 properties of rooms that can be changed via the API:

1. Video Input
1. Audio Input
1. Display Blanked
1. Volume
1. Device Muted
1. Power

> We can set the audio/video input on a room wide basis, but these are functionally aliases to set audio and video input for each individual `audioOut` and `videoOut` device in the room.

The API checks the PUT body for which attributes were passed in, and, upon presence of an attribute, the API runs through the logic defined below for each property involved to set the properties of the devices to the desired state.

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

### Set video input for all devices
1. Validate that input specified in `currentVideoInput` corresponds to the name/type of a device in the room with the `videoIn` role.
1. Retrieve all devices and their information in the room with the `videoOut` role.
1. For each device specified go through steps 3-9 specified above.
