![result link](https://github.com/ivan0124/MyHandler/blob/master/image/connectivity_update_flow_20160531_1.png)

* If JSON message has `[susiCommData][data][SenHub]` structure, we know it is `SensorHub Update` message

* After receiving [/cagent/admin/\<devID\>/deviceinfo](https://github.com/ivan0124/MyHandler/wiki/sensorhub_deviceinfo) from `WiseSnail`, 

 `IoTGWHandlerV2` need to reassemble connectivity capability for `WiseAgent`.

 Please check [[ [SensorHub Update]: IoTGWHandlerV2 to WiseAgent]] for detail.