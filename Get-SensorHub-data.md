* Step1: check if the `handlrName` is `SenHub`
* Step2: `IoTGWHandlerV2` send MQTT message [/cagent/admin/\<devID\>/agentcallbackreq](https://github.com/ivan0124/MyHandler/wiki/Get-SensorHub-data_agentcallbackreq) to `WiseSnail` get data value.

* Step3: After receiving [/cagent/admin/\<devID\>/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/Get-SensorHub-data_agentactionreq), send `command` and `content` to `WiseAgent`.

For example:

Step1: receive topic `/cagent/admin/0017000E40000000/agentcallbackreq` from `WiseAgent`

Step2: check topic message if the `handlrName` is `SenHub`

![result link](https://github.com/ivan0124/MyHandler/blob/master/image/20160616_pic_8.png)

Step3: `IoTGWHandlerV2` get message from `WiseAgent`, 

then just pass message to `WiseSnail` without any change.

Step4: `IoTGWHandlerV2` receive below message from `WiseSnail`, 

then repack `command` and `content` to `WiseAgent`

![result link](https://github.com/ivan0124/MyHandler/blob/master/image/20160616_pic_6.png)