![result link](https://github.com/ivan0124/MyHandler/blob/master/image/register_connectivity_capability_20160528.png)

* Receiving [/cagent/admin/\<devID\>/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/Gateway-OS-Info-agentactionreq) message from `WiseSnail`

* [[Identify Gateway OS Info message]]
* [[Parse Gateway OS Info message]]
* [[Add Gateway OS Info Node]] in [[Linked-list]]

* If JSON message commCmd is `116`, we know this is gateway os info message. and  has `[susiCommData][osInfo][IP]` structure, the value means:
<pre>
Valid IPv4 address: IP base device
Invalid IPv4 address: None-IP base device
</pre>

* After receiving [/cagent/admin/\<devID\>/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/Gateway-OS-Info-agentactionreq) from `WiseSnail`, 

 `IoTGWHandlerV2` add new node in [[Linked-list]]. If node exist, replace it. Then save `virtual gateway device ID` and device `IP/None-IP base type` in node.  

 Please check [[ [Gateway OS Info]: IoTGWHandlerV2 add node and save value]] for detail.

