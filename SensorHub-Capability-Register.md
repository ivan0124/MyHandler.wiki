![result link](https://github.com/ivan0124/MyHandler/blob/master/image/register_connectivity_capability_20160528.png)

* If JSON message has `[susiCommData][infoSpec][SenHub]` structure, we know it is `SensorHub Capability Register` message

* After receiving [/cagent/admin/\<devID\>/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/SensorHub-Capability-Register_agentactionreq) from `WiseSnail`, 

 `IoTGWHandlerV2` need to repack sensor hub capability for `WiseAgent`.

 Please check [[ [SendorHub Capability Register]: IoTGWHandlerV2 to WiseAgent]] for detail.