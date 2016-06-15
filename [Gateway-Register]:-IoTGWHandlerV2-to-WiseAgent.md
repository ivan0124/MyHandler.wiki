* After receiving [[Gateway register]] capability message from `WiseSnail`,

`IoTGWHandlerV2` remove `{"susiCommData":{"infoSpec":`, then pass this message to `WiseAgent
`

For example, 

we have below message from `WiseSnail`:
```json
{"susiCommData":{"infoSpec":
{
"IoTGW":
    {"WSN":
        {"WSN0":
            {"Info":
                {"e":[
                         {"n":"SenHubList","sv":"","asm":"r"},
                         {"n":"Neighbor","sv":"","asm":"r"},
                         {"n":"Name","sv":"WSN0","asm":"r"},
                         {"n":"Health","v":"100.000000","asm":"r"},
                         {"n":"sw","sv":"1.2.1.12","asm":"r"},
						 {"n":"reset","bv":"0","asm":"rw"}
				     ],
				 "bn":"Info"},
			 "bn":"0007000E40ABCDEF",
			 "ver":1
			},
		 "bn":"WSN",
		 "ver":1
		},
	 "ver":1
	}
},
"commCmd":2052,
"requestID":2001,
"agentID":"0000000E40ABCDEF",
"handlerName":"general",
"sendTS":160081020
}}

```

we will save virtual gateway and connectivity device ID to IoTGWHandlerV2 [[Linked-list]].
and repack Linked-list like below red rectangle JSON format to RMM.
![result link](https://github.com/ivan0124/MyHandler/blob/master/image/handler_20160615_1.png)


* Noet: copy above JSON format to [JSON viewer](http://jsonviewer.stack.hu/) for checking JSON format

check [[Advantech IoT Sensor Format]] for data format detail 