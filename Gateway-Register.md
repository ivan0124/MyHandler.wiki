![result link](https://github.com/ivan0124/MyHandler/blob/master/image/register_connectivity_capability_20160528.png)

* if JSON format has this JSON structure `[susiCommData][infoSpec][IoTGW]`, we know it is `Gateway Register` message

* After receiving [/cagent/admin/\<devID\>/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/agentactionreq) from `WiseSnail`, 

 `IoTGWHandlerV2` need to reassemble connectivity capability for `WiseAgent`.

 Please check [[ [Gateway Register]: IoTGWHandlerV2 to WiseAgent]] for detail.

