
`/cagent/admin/<devID>/agentcallbackreq` MQTT message example send to `WiseSnail`:
```json
{
	"susiCommData": {
		"sensorIDList": {
			"e": [
				{
					"bv": 0,
					"n": "IoTGW/WSN/0007000E40ABCDEF/Info/reset"
				}
			]
		},
		"sessionID": "3EB1A2314075A6386FDD54B2B63C8035",
		"commCmd": 525,
		"requestID": 0,
		"agentID": "",
		"handlerName": "IoTGW",
		"sendTS": 1477967496
	}
}
```
* Noet: copy above JSON format to [JSON viewer](http://jsonviewer.stack.hu/) for checking JSON format

check [[Advantech IoT Sensor Format]] for data format detail 
Edit M