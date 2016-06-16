* Step1: `IoTGWHandlerV2` send MQTT message [/cagent/admin/\<devID\>/agentcallbackreq](https://github.com/ivan0124/MyHandler/wiki/Get-SensorHub-data_agentcallbackreq) to `WiseSnail` get data value.

* Step2: After receiving [/cagent/admin/\<devID\>/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/Get-SensorHub-data_agentactionreq), send `command` and `content` to `WiseAgent`.

For example:

Step1: `IoTGWHandlerV2` get message from `WiseAgent`, 

then just pass message to `WiseSnail` without any change.

![result link](https://github.com/ivan0124/MyHandler/blob/master/image/20160616_pic_7.png)

Step2: `IoTGWHandlerV2` receive below message from `WiseSnail`, 

then repack `command` and `content` to `WiseAgent`

![result link](https://github.com/ivan0124/MyHandler/blob/master/image/20160616_pic_6.png)