
`/cagent/admin/<devID>/agentcallbackreq` MQTT message example send to `WiseSnail`:
```json
{"susiCommData":
{
"sessionID":"8EEC3C33614400A6FFAC4105D8345B9A",
"sensorIDList":
    {"e":[
	         {"n":"IoTGW/WSN/0007000E40ABCDEF/Info/Health"}
		 ]
	},
"commCmd":523,
"requestID":0,
"agentID":"",
"handlerName":"IoTGW",
"sendTS":1466065938
}
}
```
* Noet: copy above JSON format to [JSON viewer](http://jsonviewer.stack.hu/) for checking JSON format

check [[Advantech IoT Sensor Format]] for data format detail 
Edit M