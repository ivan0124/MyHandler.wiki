* After receiving [[Gateway Update]] capability message from `WiseSnail`,

`IoTGWHandlerV2` will update [[Linked-list]] node and repack Linked-list as a message, 

then pass this message to `WiseAgent
`

For example, 

IoTGWHandlerV2 has below message from `WiseSnail`.

It use `connectivity device ID` to get Linked-list node then update node with `SenHubList` and `Neighbor` data.

![result link](https://github.com/ivan0124/MyHandler/blob/master/image/20160616_pic_1.png)


* Noet: copy above JSON format to [JSON viewer](http://jsonviewer.stack.hu/) for checking JSON format

check [[Advantech IoT Sensor Format]] for data format detail 