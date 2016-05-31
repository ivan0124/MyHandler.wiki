![result link](https://github.com/ivan0124/MyHandler/blob/master/image/device_relationship.png)

`IoTGWHandlerV2` is a `WiseAgent` plugin which will receive MQTT message from `WiseSnail` and repack message to WiseAgent

Function | MQTT broker topic
------------ | -------------
[[Connectivity Register]] | [/cagent/admin/+/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/agentactionreq)
[[Connectivity Update]] | [/cagent/admin/+/deviceinfo](https://github.com/ivan0124/MyHandler/wiki/deviceinfo)
[[SensorHub Register]] | [/cagent/admin/+/agentinfoack](https://github.com/ivan0124/MyHandler/wiki/agentinfoack)
[[SensorHub Update]] | [/cagent/admin/+/deviceinfo](https://github.com/ivan0124/MyHandler/wiki/sensorhub_deviceinfo)
[[SensorHub Disconnect]] | [[/cagent/admin/+/willmessage]]
[[Get SensorHub data]] | [[/cagent/admin/+/agentcallbackreq]]
[[Set SensorHub data]] | [[/cagent/admin/+/agentcallbackreq]]

