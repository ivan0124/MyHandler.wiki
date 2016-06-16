![result link](https://github.com/ivan0124/MyHandler/blob/master/image/sensorhub_register_flow_20160531_1.png)

* If JSON message has `[susiCommData][type]` structure and its' type is `SenHub`, we know it is `SensorHub Register` message

* After receiving [/cagent/admin/\<devID\>/agentinfoack](https://github.com/ivan0124/MyHandler/wiki/agentinfoack) from `WiseSnail`, 

 `IoTGWHandlerV2` need to repack sensor hub for `WiseAgent`.

 Please check [[ [SensorHub Register]: IoTGWHandlerV2 to WiseAgent]] for detail.