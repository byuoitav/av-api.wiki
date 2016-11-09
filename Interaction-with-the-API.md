## Interaction overview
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

It is also possible to combine both approaches: define an input for all displays in the room, then explicitly specify input(s) for one or more device(s) in the room. In the following example all displays in the room are set to `cp1`, and then we override this setting for a specific device by specifying input `roku` for `display3`:
```
{
  "currentVideoInput": "cp1",
  "displays" :[{
    "name": "display3",
    "input": "roku"
  }]
}
```

An example of a full payload with a value for all available properties follows.

```
{
  "currentVideoInput": "computer",
  "currentAudioInput": "comptuer",
  "power": "on",
  "displays": [{
    "name": "dp1",
    "power": "on",
    "input": "roku",
    "blanked": false
  }],
  "audioDevices": [{
    "name": "audio1",
    "power": "standby",
    "input": "roku",
    "muted": false,
    "volume": 50
  }]
}
```