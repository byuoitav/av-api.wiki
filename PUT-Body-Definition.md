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