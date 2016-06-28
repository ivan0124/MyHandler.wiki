Example:

`IoTGWHandlerV2` receive `/cagent/admin/<devID>/agentactionreq` MQTT message from `WiseSnail`:
```json
{
    "susiCommData": {
        "commCmd": 130,
        "handlerName": "general",
        "result":"SUCCESS",
        "sessionID": "123465"
   }
}
```
or

```json
{
    "susiCommData": {
        "commCmd": 130,
        "handlerName": "general",
        "result":"FALSE",
        "sessionID": "123465"
   }
}
```
* Noet: copy above JSON format to [JSON viewer](http://jsonviewer.stack.hu/) for checking JSON format

check [[Advantech IoT Sensor Format]] for data format detail 