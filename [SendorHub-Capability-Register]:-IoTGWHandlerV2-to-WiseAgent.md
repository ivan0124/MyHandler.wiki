* After receiving [[SensorHub Capability Register]] message from `WiseSnail`,

`IoTGWHandlerV2` will save `connectivity type`, `connectivity Info`, `connectivity device ID` and `virtual gateway device ID` to [[Linked-list]] node.

Then repack `Linked-list` node as a message and pass to `WiseAgent`

Below is a example message from WiseSnail for reference:
![result link](https://github.com/ivan0124/MyHandler/blob/master/image/20160616_pic_2.png)


* Noet: copy above JSON format to [JSON viewer](http://jsonviewer.stack.hu/) for checking JSON format

check [[Advantech IoT Sensor Format]] for data format detail 