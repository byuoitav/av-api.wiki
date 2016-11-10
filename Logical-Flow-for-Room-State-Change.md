## TL;DR
The AV API makes decisions based on a user-provided JSON payload and information in a database to set devices to a desired state.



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
>Note: It may be useful to reference the [AV API configuration database schema](https://raw.githubusercontent.com/byuoitav/configuration-database-microservice/master/docs/schema.png) and the [[Logical Constructs Explanation|Logical Constructs Internal to the API Service]] while reviewing this section.

1. Get room configuration for room from Database
1. Order commands in the configuration based on priority
1. For each command call:
  1. `Evaluate()`
  1. `Validate()`
  1. If `Validate()` returns true - aggregate list of ActionStructures with those generated previously
1. Call `Reconcile()` with list of all ActionStructures generated
1. For each action in the list returned by `Reconcile()`
  1. Replace Endpoint parameters with those in the ActionStructure
  1. Make GET request against the command URL
  1. Report command execution to ELK
1. Return new state + report of actions taken

