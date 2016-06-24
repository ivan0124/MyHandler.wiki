![result link](https://github.com/ivan0124/MyHandler/blob/master/image/device_relationship.png)

`IoTGWHandlerV2` is a `WiseAgent` plugin which will receive MQTT message from `WiseSnail` and repack message to WiseAgent

Functionality | MQTT broker topic
------------ | -------------
[[Gateway OS Info]] | [/cagent/admin/\<devID\>/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/Gateway-OS-Info-agentactionreq)
[[Gateway Capability Register]] | [/cagent/admin/\<devID\>/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/agentactionreq)
[[Gateway Update]] | [/cagent/admin/\<devID\>/deviceinfo](https://github.com/ivan0124/MyHandler/wiki/deviceinfo)
[[SensorHub Connect]] | [/cagent/admin/\<devID\>/agentinfoack](https://github.com/ivan0124/MyHandler/wiki/agentinfoack)
[[SensorHub Capability Register]] | [/cagent/admin/\<devID\>/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/SensorHub-Capability-Register_agentactionreq)
[[SensorHub Update]] | [/cagent/admin/\<devID\>/deviceinfo](https://github.com/ivan0124/MyHandler/wiki/sensorhub_deviceinfo)
[[SensorHub Disconnect]] | /cagent/admin/\<devID\>/willmessage
[[Get Connectivity data]] | [/cagent/admin/\<devID\>/agentcallbackreq](https://github.com/ivan0124/MyHandler/wiki/Get_connectivity_data_agentcallbackreq) [/cagent/admin/\<devID\>/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/Get_connectivity_data_agentactionreq)
[[Get SensorHub data]] | [/cagent/admin/\<devID\>/agentcallbackreq](https://github.com/ivan0124/MyHandler/wiki/Get-SensorHub-data_agentcallbackreq) [/cagent/admin/\<devID\>/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/Get-SensorHub-data_agentactionreq)
[[Set SensorHub data]] | [/cagent/admin/\<devID\>/agentcallbackreq](https://github.com/ivan0124/MyHandler/wiki/Set_SensorHub_data_agentcallbackreq) [/cagent/admin/\<devID\>/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/Set_SensorHub_data_agentactionreq)

[[Gateway OS Info agentactionreq]]