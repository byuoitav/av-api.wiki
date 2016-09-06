> This page is a place for rough, shared thoughts. Nothing below should be seen by the end-user as actual documentation.

## API Routes
Basic (user-facing) API:
```
/building
/building/:building
/building/:building/room
/building/:building/room/:room

/room
```

Advanced (troubleshooting) API:
```
/building/:building/room/:room/device/:device
```

## Room Capabilities
- Change video input
- Change audio input
- Volume up/down
- Blanking display

## Device Capabilities
- `power`

## Allowed Names
|Inputs|Outputs|
|---|---|
|computer|projector|
|chromecast|tv|
|apple_tv|hdmi_out|
|hdmi||
|iptv||
|vga||
|composite||
|hdmi(_1, _2, _3, ...)||

## Room Definition
> This will be documented in a Swagger document later.

Allowed methods: GET and PUT

GET Return
```
{
	"name": "ITB-1100A",
	"building": "ITB",
	"description": "An awesome room",
	"muted": false,
	"volume": 50,
	"inputs": [
		"computer",
		"appleTV"
	],
	"currentInput": "computer",
	"displays": [{
		"name": "dp1",
		"type": "projector",
		"power": "on",
		"blanked": true
	}]
}
```

PUT Body
```
{
	"currentVideoInput": "computer",
        "currentAudioInput": "computer",
	"displays": [{
		"name": "dp1",
		"power": "on",
		"blanked": false
	}],
	"audioDevices": [{
                "name": "a1",
                "power": "on",
                "muted": false,
                "volume": 50
        }]
}
```

## Logic Flow
> Change room Input to Primary Display

1. FindPrimaryDisplay
1. GetPrimaryDisplayProtocol/Address
1. FindMicroservice associated with protocol
1. Find command to change input from microservice
1. Send change command to microservice w/address + commands

## Things That Were Decided
- Configuration information is stored in the central database
- State information is stored in the local databases (everything in the put body)
- Default state information is in the central database
- Central and remote databases have the same schema
- When we query state (from the master API), it asks the Pi for the room state
- Pi’s always pull from the master database, never push
- When we query device state it goes directly to the device
- Pi’s query the devices under their stewardship to monitor local things for power and health
- Database is not used for monitoring (use Elastic, dummy) [if you care about a certain time for a certain event, we’re not putting that in our database]
