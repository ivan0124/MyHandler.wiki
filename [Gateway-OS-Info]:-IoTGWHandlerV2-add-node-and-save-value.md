* After receiving [[Gateway OS Info]] message from `WiseSnail`,

`IoTGWHandlerV2` will save `virtual gateway device ID` and device `IP/None-IP base type` in [[Linked-list]] node.

Below is a example message from WiseSnail for reference:
![result link](https://github.com/ivan0124/MyHandler/blob/master/image/20160624_pic_1.png)

<pre>
Valid IPv4 address: IP base device
Invalid IPv4 address: None-IP base device
</pre>

* Noet: copy above JSON format to [JSON viewer](http://jsonviewer.stack.hu/) for checking JSON format

check [[Advantech IoT Sensor Format]] for data format detail 