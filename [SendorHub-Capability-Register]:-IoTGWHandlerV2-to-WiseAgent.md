* After receiving [[SensorHub Capability Register]] message from `WiseSnail`,

`IoTGWHandlerV2` will pass `devID` and `{"infoSpec":{...}}` message to `WiseAgent`.

Below is a example message from WiseSnail for reference:

receive topic is `/cagent/admin/0017000E40000000/agentactionreq`, so `devID` is `0017000E40000000`

![result link](https://github.com/ivan0124/MyHandler/blob/master/image/20160616_pic_4.png)


* Noet: copy above JSON format to [JSON viewer](http://jsonviewer.stack.hu/) for checking JSON format

check [[Advantech IoT Sensor Format]] for data format detail 