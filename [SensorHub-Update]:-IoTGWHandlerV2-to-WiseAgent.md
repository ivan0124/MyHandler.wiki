* After receiving [[SensorHub Register]] capability message from `WiseSnail`,

`IoTGWHandlerV2` remove `{"susiCommData":`, then pass this message to `WiseAgent
`

For example, 

we have below message from `WiseSnail` removing `{"susiCommData":`,
```json
{"susiCommData":  
    {
	 "devID":"0017000E40000001",
	 "hostname":"AAA",
	 "sn":"0017000E40000001",
	 "mac":"0017000E40000001",
	 "version":"3.1.23",
	 "type":"SenHub",
	 "product":"WISE-1020",
	 "manufacture":"",
	 "status":"1",
	 "commCmd":1,
	 "requestID":30002,
	 "agentID":"0017000E40000001",
	 "handlerName":"general",
	 "sendTS":160081026
    }
}
```

After remove `{"susiCommData"`, we will pass below message to `WiseAgent`
```json
{
    "devID":"0017000E40000001",
	"hostname":"AAA",
	"sn":"0017000E40000001",
	"mac":"0017000E40000001",
	"version":"3.1.23",
	"type":"SenHub",
	"product":"WISE-1020",
	"manufacture":"",
	"status":"1",
	"commCmd":1,
	"requestID":30002,
	"agentID":"0017000E40000001",
	"handlerName":"general",
	"sendTS":160081026
}
```

* Noet: copy above JSON format to [JSON viewer](http://jsonviewer.stack.hu/) for checking JSON format

check [[Advantech IoT Sensor Format]] for data format detail 