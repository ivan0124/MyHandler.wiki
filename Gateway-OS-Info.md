![result link](https://github.com/ivan0124/MyHandler/blob/master/image/register_connectivity_capability_20160528.png)

* If JSON message has `[susiCommData][osInfo][IP]` structure, the value means:
<pre>
Valid IPv4 address: IP base device
Invalid IPv4 address: None-IP base device
</pre>

* After receiving [/cagent/admin/\<devID\>/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/Gateway-OS-Info-agentactionreq) from `WiseSnail`, 

 `IoTGWHandlerV2` need to do follow things:
<pre>
step1: add [[Linked-list]] node and save virtual 'gateway device ID' and device 'IP/None-IP base type'  
</pre>
repack connectivity capability for `WiseAgent`.

 Please check [[ [Gateway Capability Register]: IoTGWHandlerV2 to WiseAgent]] for detail.
