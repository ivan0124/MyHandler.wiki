Example:

`IoTGWHandlerV2` receive `/cagent/admin/<devID>/agentactionreq` MQTT message from `WiseSnail`:
```json
{"susiCommData":{
"osInfo":
    {
        "cagentVersion":"3.1.23",
	    "cagentType":"IoTGW",
	    "osVersion":"SnailOS",
	    "biosVersion":"",
	    "platformName":"",
	    "processorName":"SnailGW",
	    "osArch":"SnailX86",
	    "totalPhysMemKB":123,
	    "macs":"000E40ABCDEF",
	    "IP":"192.168.0.100"
	},
"commCmd":116,
"requestID":109,
"agentID":"0000000E40ABCDEF",
"handlerName":"general",
"sendTS":1466730390
}}
```
* Noet: copy above JSON format to [JSON viewer](http://jsonviewer.stack.hu/) for checking JSON format

check [[Advantech IoT Sensor Format]] for data format detail 