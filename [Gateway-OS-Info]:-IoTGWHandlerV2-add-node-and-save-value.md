* After receiving [[Gateway OS Info]] message from `WiseSnail`,

`IoTGWHandlerV2` will save `virtual gateway device ID` and device `IP/None-IP base type` in [[Linked-list]] node.

Below is a example message from WiseSnail for reference:
![result link](https://github.com/ivan0124/MyHandler/blob/master/image/20160624_pic_1.png)
Step1: add [[Linked-list]] node, `node.nodeType` = `TYPE_GATEWAY`

`TYPE_GATEWAY` is defined as below in [MqttHal.h] (https://github.com/ivan0124/MyHandler/blob/master/Yocto/IoTGWHandlerV2/MqttHal.h)
<pre>
typedef enum {
        DEVICE_TYPE_UNKNOWN = 0,
        TYPE_GATEWAY,
	    TYPE_CONNECTIVITY,
        TYPE_SENSOR_HUB
} DEVICE_TYPE;
</pre>

Step2: because it's IP base, [[Linked-list]] `node.virtualGatewayOSInfo` = OS_IP_BASE

`OS_IP_BASE` is defined as below in [MqttHal.h] (https://github.com/ivan0124/MyHandler/blob/master/Yocto/IoTGWHandlerV2/MqttHal.h)
<pre>
typedef enum {
    OS_TYPE_UNKNOWN = 0,
    OS_NONE_IP_BASE,
	OS_IP_BASE
} GATEWAY_OS_INFO_TYPE;
</pre>

Step3: because `agentID`=`0000000E40ABCDEF`,  [[Linked-list]] `node.virtualGatewayDevID` = `0000000E40ABCDEF`

* Noet: copy above JSON format to [JSON viewer](http://jsonviewer.stack.hu/) for checking JSON format

check [[Advantech IoT Sensor Format]] for data format detail 