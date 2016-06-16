* After receiving [[Gateway register]] capability message from `WiseSnail`,

`IoTGWHandlerV2` remove `{"susiCommData":{"infoSpec":`, then pass this message to `WiseAgent
`

For example,
 
we will save virtual gateway and connectivity device ID to IoTGWHandlerV2 [[Linked-list]].
and repack Linked-list like below red rectangle JSON format to RMM.
![result link](https://github.com/ivan0124/MyHandler/blob/master/image/handler_20160615_1.png)


* Noet: copy above JSON format to [JSON viewer](http://jsonviewer.stack.hu/) for checking JSON format

check [[Advantech IoT Sensor Format]] for data format detail 