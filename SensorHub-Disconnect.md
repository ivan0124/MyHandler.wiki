### Case 1: Virtual gateway device ID

For example:

* Step1: when receive `/cagent/admin/0000000E40ABCDEF/willmessage` topic, 

use `0000000E40ABCDEF` to compare all `virtualGatewayDevID` in [[Linked-list]].

* Step2: when find `Linked-list node`, so we know it is `virtual gateway device ID`.

send this node's all `sensor hub device ID` to WiseAgent (RMM) to disconnect sensor hub.

* Step3: delete this `Linked-list node`, then repack Linked-list and update to `WiseAgent`(RMM) 

### Case 2: Sensor hub device ID

For example:

* Step1: when receive `/cagent/admin/0017000E40000000/willmessage` topic, 

use `0017000E40000000` to compare all `virtualGatewayDevID` in [[Linked-list]].

* Step2: when not found `Linked-list node`, so we know it is NOT `virtual gateway device ID`.

* Step3: send `sensor hub device ID`(0017000E40000000) to WiseAgent (RMM) to disconnect sensor hub.