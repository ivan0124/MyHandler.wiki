* After receiving [[Gateway register]] capability message from `WiseSnail`,

`IoTGWHandlerV2` will save `connectivity type`, `connectivity Info`, `virtual gateway device ID`, `connectivity device ID` and 

`connectivity info` to [[Linked-list]] node.

Then repack Linked-list node as a message and pass to `WiseAgent`

For example,
 
we will save virtual gateway and connectivity device ID to IoTGWHandlerV2 [[Linked-list]].
and repack Linked-list like below red rectangle JSON format to WiseAgent.
![result link](https://github.com/ivan0124/MyHandler/blob/master/image/20160616_pic_2.png)


* Noet: copy above JSON format to [JSON viewer](http://jsonviewer.stack.hu/) for checking JSON format

check [[Advantech IoT Sensor Format]] for data format detail 