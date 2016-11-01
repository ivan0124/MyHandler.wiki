![result link](https://github.com/ivan0124/MyHandler/blob/master/image/device_relationship.png)

`IoTGWHandlerV2` is a `WiseAgent` plugin which will receive MQTT message from `WiseSnail` and repack message to WiseAgent

Functionality |MQTT broker topic | commCmd 
------------ |---------| -------------
[[HeartBeat]] | [/cagent/admin/\<devID\>/notify](https://github.com/ivan0124/MyHandler/wiki/HeartBeat-notify)
[[Query HeartBeat Parameter]] | [/cagent/admin/\<devID\>/agentcallbackreq](https://github.com/ivan0124/MyHandler/wiki/Query-HeartBeat-agentcallbackreq) [/cagent/admin/\<devID\>/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/Query-HeartBeat-agentactionreq) | 127,128
[[Update HeartBeat Parameter]] | [/cagent/admin/\<devID\>/agentcallbackreq](https://github.com/ivan0124/MyHandler/wiki/Update-HeartBeat-agentcallbackreq) [/cagent/admin/\<devID\>/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/Update-HeartBeat-agentactionreq) | 129,130
[[Re-Connect]] |[/cagent/admin/\<devID\>/agentcallbackreq](https://github.com/ivan0124/MyHandler/wiki/Re-connect-agentcallbackreq) | 125
[[Gateway Connect]] | [/cagent/admin/\<devID\>/agentinfoack](https://github.com/ivan0124/MyHandler/wiki/Gateway-agentinfoack) | 1
[[Gateway OS Info]] | [/cagent/admin/\<devID\>/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/Gateway-OS-Info-agentactionreq) | 116
[[Gateway Capability Register]] | [/cagent/admin/\<devID\>/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/agentactionreq) | 2052
[[Gateway Update]] | [/cagent/admin/\<devID\>/deviceinfo](https://github.com/ivan0124/MyHandler/wiki/deviceinfo) | 2055
[[SensorHub Connect]] | [/cagent/admin/\<devID\>/agentinfoack](https://github.com/ivan0124/MyHandler/wiki/agentinfoack) | 1
[[SensorHub Capability Register]] | [/cagent/admin/\<devID\>/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/SensorHub-Capability-Register_agentactionreq) | 2052
[[SensorHub Update]] | [/cagent/admin/\<devID\>/deviceinfo](https://github.com/ivan0124/MyHandler/wiki/sensorhub_deviceinfo) | 2055
[[SensorHub Disconnect]] | [/cagent/admin/\<devID\>/willmessage](https://github.com/ivan0124/MyHandler/wiki/VGW_willmessage)
[[Get Connectivity data]] | [/cagent/admin/\<devID\>/agentcallbackreq](https://github.com/ivan0124/MyHandler/wiki/Get_connectivity_data_agentcallbackreq) [/cagent/admin/\<devID\>/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/Get_connectivity_data_agentactionreq) | 523,524
[[Set Connectivity data]]|[/cagent/admin/\<devID\>/agentcallbackreq](https://github.com/ivan0124/MyHandler/wiki/Set_connectivity_data_agentcallbackreq)  [/cagent/admin/\<devID\>/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/Set_connectivity_data_agentactionreq)|525,526
[[Get SensorHub data]] | [/cagent/admin/\<devID\>/agentcallbackreq](https://github.com/ivan0124/MyHandler/wiki/Get-SensorHub-data_agentcallbackreq) [/cagent/admin/\<devID\>/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/Get-SensorHub-data_agentactionreq) | 523,524
[[Set SensorHub data]] | [/cagent/admin/\<devID\>/agentcallbackreq](https://github.com/ivan0124/MyHandler/wiki/Set_SensorHub_data_agentcallbackreq) [/cagent/admin/\<devID\>/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/Set_SensorHub_data_agentactionreq) | 525,526

[[Set_connectivity_data_agentactionreq]]