![result link](https://github.com/ivan0124/MyHandler/blob/master/image/device_relationship.png)

`IoTGWHandlerV2` is a `WiseAgent` plugin which will receive MQTT message from `WiseSnail` and repack message to WiseAgent

Functionality | MQTT broker topic
------------ | -------------
[[Gateway Capability Register]] | [/cagent/admin/\<devID\>/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/agentactionreq)
[[Gateway Update]] | [/cagent/admin/\<devID\>/deviceinfo](https://github.com/ivan0124/MyHandler/wiki/deviceinfo)
[[SensorHub Register]] | [/cagent/admin/\<devID\>/agentinfoack](https://github.com/ivan0124/MyHandler/wiki/agentinfoack)
[[SensorHub Capability Register]] | [/cagent/admin/\<devID\>/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/SensorHub-Capability-Register_agentactionreq)
[[SensorHub Update]] | [/cagent/admin/\<devID\>/deviceinfo](https://github.com/ivan0124/MyHandler/wiki/sensorhub_deviceinfo)
[[Get Connectivity data]] | [/cagent/admin/\<devID\>/agentcallbackreq](https://github.com/ivan0124/MyHandler/wiki/Get-SensorHub-data_agentcallbackreq) [/cagent/admin/\<devID\>/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/Get-SensorHub-data_agentactionreq)
[[SensorHub Disconnect]] | /cagent/admin/\<devID\>/willmessage
[[Get SensorHub data]] | [/cagent/admin/\<devID\>/agentcallbackreq](https://github.com/ivan0124/MyHandler/wiki/Get-SensorHub-data_agentcallbackreq) [/cagent/admin/\<devID\>/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/Get-SensorHub-data_agentactionreq)
[[Set SensorHub data]] | [/cagent/admin/\<devID\>/agentcallbackreq]
