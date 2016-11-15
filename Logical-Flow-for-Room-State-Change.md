## TL;DR
The AV API makes decisions based on a user-provided JSON payload and information in a database (AV DB) to set devices to a desired state.



### Mapping state to commands

The AV API is a RESTful service. To modify a state, the consumer sends a PUT request with a JSON payload. For example, if we send the following JSON payload:

```
{
  "displays": [{
      "name": "D1",
      "power": "on"
    }]  
}
```

To the endpoint `/buildings/ITB/rooms/1001D`, we're effectively telling the API "in the ITB, room 1001D, set the power state of display D1 to on."

It is the purpose of the AV API to generate and then execute the **command** (or commands) required to place the room into the state requested by the user. The AV API executes commands by calling RPC endpoints on microservices that correspond to a command and protocol. 

Thus the JSON body passed to the AV API: 

```
{
  "displays": [{
      "name": "D1",
      "power": "on"
    }]  
}
```

is then translated to the command: 

```
  http://sony-control-microservice/10.10.10.10/power/on
```

Implying the intermediary mappings of:

1. Device `D1` in room `ITB-1001D` is a device that can be communicated with via the `sony-control-microservice`. 
1. Device `D1` has address of `10.10.10.10`
1. The property `power` with the value of `on` corresponds to the command endpoint `power/on` 

The AV-API maintains these mappings in the AV DB, as well as any logic surrounding command execution for a given room. 


### Steps
>Note: It may be useful to reference the [AV API configuration database schema](https://raw.githubusercontent.com/byuoitav/configuration-database-microservice/master/docs/schema.png) and the [[Logical Constructs Explanation|Logical Constructs Internal to the API Service]] while reviewing this section.

1. Get room configuration for room from database
1. For each [[command evaluator|Logical-Constructs-Internal-to-the-API-Service#command-evaluator]] in the [[configuration|Logical-Constructs-Internal-to-the-API-Service#room-configuration]], call:
  1. `[[Evaluate()|Logical-Constructs-Internal-to-the-API-Service#evaluate]]`
  1. `[[Validate()|Logical-Constructs-Internal-to-the-API-Service#validate]]`
  1. If `Validate()` returns true - aggregate list of ActionStructures with those generated previously
1. Call `Reconcile()` with list of all ActionStructures generated
1. For each action in the list returned by `Reconcile()`
  1. Replace Endpoint parameters with those in the ActionStructure
  1. Make GET request against the command URL
  1. Report command execution to ELK
1. Return new state + report of actions taken

