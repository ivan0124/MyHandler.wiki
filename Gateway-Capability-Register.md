![result link](https://github.com/ivan0124/MyHandler/blob/master/image/register_connectivity_capability_20160528.png)

* Receiving [/cagent/admin/\<devID\>/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/agentactionreq) from `WiseSnail`, 


* [[Identify Gateway Capability Register message]]

* [[Parse Gateway Capability Register message]]

* [[Add Connectivity Info Node]] in [[Linked-list]]

* [[Build Gateway Capability Register Info]] from [[Linked-list]]

* Register [Gateway Capability Register Info](https://github.com/ivan0124/MyHandler/wiki/Build-Gateway-Capability-Register-Info) to RMM


* If JSON message has `[susiCommData][infoSpec][IoTGW]` structure, we know it is `Gateway Register` message

* After receiving [/cagent/admin/\<devID\>/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/agentactionreq) from `WiseSnail`, 

 `IoTGWHandlerV2` need to repack connectivity capability for `WiseAgent`.

 Please check [[ [Gateway Capability Register]: IoTGWHandlerV2 to WiseAgent]] for detail.
