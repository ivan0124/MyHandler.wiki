Example:

`IoTGWHandlerV2` publish `/cagent/admin/<devID>/agentcallbackreq` MQTT message to `WiseSnail`:
```json
{
    "susiCommData": {
        "commCmd": 127,
        "handlerName": "general",
        "sessionID": "123465"
   }
}
```
* Noet: copy above JSON format to [JSON viewer](http://jsonviewer.stack.hu/) for checking JSON format

check [[Advantech IoT Sensor Format]] for data format detail