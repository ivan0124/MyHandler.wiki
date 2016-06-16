* After receiving [[SensorHub Register]] capability message from `WiseSnail`,

`IoTGWHandlerV2` remove `{"susiCommData":`, then pass this message to `WiseAgent
`

For example, 

we have below message from `WiseSnail` removing `{"susiCommData":`,
![result link](https://github.com/ivan0124/MyHandler/blob/master/image/20160616_pic_3.png)

* Noet: copy above JSON format to [JSON viewer](http://jsonviewer.stack.hu/) for checking JSON format

check [[Advantech IoT Sensor Format]] for data format detail 