Example:

`IoTGWHandlerV2` publish `/cagent/admin/<devID>/agentcallbackreq` MQTT message to `WiseSnail`:
```json
{
    "susiCommData": {
        "commCmd": 129,
        "handlerName": "general",
        "heartbeatrate": 60,
        "sessionID": "123465"
   }
}

```
* Noet: copy above JSON format to [JSON viewer](http://jsonviewer.stack.hu/) for checking JSON format

check [[Advantech IoT Sensor Format]] for data format detail