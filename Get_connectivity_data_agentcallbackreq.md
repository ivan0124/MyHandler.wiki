`/cagent/admin/<devID>/agentcallbackreq` MQTT message example send to `WiseSnail`:
```json
{"susiCommData":
{
"sessionID":"2746E3B65BAB115338B9668CDC5C35C4",
"sensorIDList":
    {"e":[
	         {"n":"SenHub/Info/sw"}
		 ]
	},
"commCmd":523,
"requestID":0,
"agentID":"",
"handlerName":"SenHub",
"sendTS":1466057267
}
}
```
* Noet: copy above JSON format to [JSON viewer](http://jsonviewer.stack.hu/) for checking JSON format

check [[Advantech IoT Sensor Format]] for data format detail 