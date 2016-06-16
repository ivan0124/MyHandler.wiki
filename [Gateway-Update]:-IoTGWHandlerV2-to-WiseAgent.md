* After receiving [[Gateway Update]] capability message from `WiseSnail`,

`IoTGWHandlerV2` will update [[Linked-list]] node and repack Linked-list as a message, 

then pass this message to `WiseAgent
`

For example, 

IoTGWHandlerV2 has below message from `WiseSnail`.

It use `connectivity device ID` to get node then update the `SenHubList` and `Neighbor` data

```json
{"susiCommData":{"data":
{
"IoTGW":
    {"WSN":
	   {"WSN0":
	       {"Info":
		       {"e":[
			            {"n":"SenHubList","sv":"0017000E40000000,0017000E40000001"},
						{"n":"Neighbor","sv":"0017000E40000000,0017000E40000001"},
						{"n":"Name","sv":"WSN0"},
						{"n":"Health","v":"100.000000"},
						{"n":"sw","sv":"1.2.1.12"},
						{"n":"reset","bv":"0"}
					],
				"bn":"Info"
			   },
			"bn":"0007000E40ABCDEF",
			"ver":1
		   },
		"bn":"WSN"
	   },
	 "ver":1
    }
},
"commCmd":2055,
"requestID":2001,
"agentID":"0000000E40ABCDEF",
"handlerName":"general",
"sendTS":160081025
}}
```

After remove `{"susiCommData":{"data":`, we will pass below message to `WiseAgent`
```json
{"IoTGW":
    {"Ethernet":
        {"Ethernet0":
            {"Info":
                {"e":[
                     {"n":"SenHubList","sv":"0007080027549737"},
                     {"n":"Neighbor","sv":""},
                     {"n":"Health","v":100},
                     {"n":"Name","sv":"Ethernet0","asm":"r"},
                     {"n":"sw","sv":"1.2.1.12"},
                     {"n":"reset","bv":0}],
                 "bn":"Info"
                },
             "bn":"0007080027549737",
             "ver":1
            },
         "bn":"Ethernet"
        },
     "ver":1
    }
}
```

* Noet: copy above JSON format to [JSON viewer](http://jsonviewer.stack.hu/) for checking JSON format

check [[Advantech IoT Sensor Format]] for data format detail 