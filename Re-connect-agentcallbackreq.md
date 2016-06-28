Example:

`IoTGWHandlerV2` publish `/cagent/admin/<devID>/agentcallbackreq` MQTT message to `WiseSnail`:
```json
{
    "susiCommData": {
        "commCmd": 125,
        "handlerName": "general",
        "response": {
            "statuscode": 4,
            "msg": "Reconnect"
        }
    }
}

```
* Noet: copy above JSON format to [JSON viewer](http://jsonviewer.stack.hu/) for checking JSON format

check [[Advantech IoT Sensor Format]] for data format detail