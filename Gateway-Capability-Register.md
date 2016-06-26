![result link](https://github.com/ivan0124/MyHandler/blob/master/image/register_connectivity_capability_20160528.png)

![result link](https://github.com/ivan0124/MyHandler/blob/master/image/register_connectivity_capability_20160528.png)

* Receiving [/cagent/admin/\<devID\>/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/agentactionreq) from `WiseSnail`, 


* [[Identify Gateway OS Info message]]

* [[Parse Gateway OS Info message]]

* [[Add Gateway OS Info Node]] in [[Linked-list]]


* If JSON message has `[susiCommData][infoSpec][IoTGW]` structure, we know it is `Gateway Register` message

* After receiving [/cagent/admin/\<devID\>/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/agentactionreq) from `WiseSnail`, 

 `IoTGWHandlerV2` need to repack connectivity capability for `WiseAgent`.

 Please check [[ [Gateway Capability Register]: IoTGWHandlerV2 to WiseAgent]] for detail.
