## TL;DR
The AV API makes decisions based on a user-provided JSON payload and information in a database to set devices to a desired state.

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

### Mapping state to commands

The AV API is a RESTful service. Interaction occurs by requesting and setting the state of resources. Sending a PUT request with the JSON payload of:

```
{
  "displays": [{
      "name": "D1",
      "power": "on"
    }]  
}
```

To the endpoint `/buildings/ITB/rooms/1001D` is saying "in room 1001D in the ITB, set the power state of display D1 to on."

It is the purpose of the AV API to generate, and then execute the **command** (or commands) required to place the room into the state requested by the user. In the AV API commands are executed by calling RPC endpoints on microservices that correspond to a command and protocol. 

Thus the body 

```
{
  "displays": [{
      "name": "D1",
      "power": "on"
    }]  
}
```

Must be translated to the command: 

```
  http://sony-control-microservice/10.10.10.10/power/on
```

Implying the intermediary mappings of 

1. Device `D1` in room `ITB-1001D` is a device that can be communicated with via the `sony-control-microservice`. 
1. Device `D1` has address of `10.10.10.10`
1. The property `power` with the value of `on` corresponds to the command endpoint `power/on` 

The AV-API maintains these mappings, as well as any logic surrounding command execution for a given room. 


### Steps
>Note: It may be useful to reference the [AV API configuration database schema](https://raw.githubusercontent.com/byuoitav/configuration-database-microservice/master/docs/schema.png) while reviewing this section.

1. Get room configuration for room from Database
  - Configuration contains a `Reconcile()` action
  - Configuration contains commands for the configuration
    - Each command contains
      - Priority
      - `Evaluate()` and `Validate()` action
1. Order commands in the configuration based on priority
1. For each command call:
  1. `Evaluate()`
    - `Evaluate()` takes a the information in the PUT body + room information and returns a list of actions corresponding to that command.
        - Can perform any sort of inner-command logic required for the configuration (i.e. scaling volume levels)
        - Each action contains
          - A device
          - A command name
          - A set of parameters (if necessary for the action)
  1. `Validate()`
        - `Validate()` takes the list of commands and checks if the commands/parameters are valid for the device specified. Returns true/false
        - If validate returns true, add to compiled list of actions from all commands
1. Once list of actions has been compiled for all commands in the configuration, call `Reconcile()`
    - `Reconcile()` takes the list of actions and can perform any sort of checking, reordering, or any other configuration specific actions that are inter-action, and returns an ordered list of actions. (the logic is dependent on the interplay of actions/commands. i.e. Always turn D1 on before D2)
1. For each action in the list, execute it. 
1. Return new state + report of actions taken.

