* Add [[Linked-list]] node, assign belwo values:

**nodeType**=TYPE_GATEWAY, value is defined in [[Gateway OS Device Type]]
***
**virtualGatewayDevID** value is from [[Gateway OS Info message: device type]]

***

**virtualGatewayOSInfo** value is from [[Gateway OS Info message: virtual gateway device ID]]

***

<pre>
typedef enum {
    OS_TYPE_UNKNOWN = 0,
    OS_NONE_IP_BASE,
	OS_IP_BASE
} GATEWAY_OS_INFO_TYPE;
</pre>

[[Gateway OS Device Type]]
[[Node Type]]