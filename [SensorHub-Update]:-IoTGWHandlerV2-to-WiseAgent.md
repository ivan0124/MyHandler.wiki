* After receiving [[SensorHub Update]] capability message from `WiseSnail`,

`IoTGWHandlerV2` remove `{"susiCommData":{"data":`, then pass this message to `WiseAgent
`

For example, 

we have below message from `WiseSnail` removing `{"susiCommData":{"data":`,
```json
{"susiCommData":{"data":
    {"SenHub":
	    {"SenData":
		    {"e":[
			     {"n":"Temperature","v":0.000000},
				 {"n":"Humidity","v":56.000000},
				 {"n":"GPIO1","bv":0},
				 {"n":"GPIO2","bv":0}
				 ],
		     "bn":"SenData"
			},
		 "Info":
		    {"e":[
			     {"n":"Name","sv":"123456789012345678901234567890","asm":"rw"},
				 {"n":"sw","sv":"1.0.00","asm":"r"},
				 {"n":"reset","bv":"0","asm":"rw"}
				 ],
			 "bn":"Info"
			},
		 "Net":
		     {"e":[
			      {"n":"sw","sv":"1.0.00","asm":"r"},
				  {"n":"Neighbor","sv":"","asm":"r"},
				  {"n":"Health","v":"100.000000","asm":"r"}
				  ],
			  "bn":"Net"
			 },
		 "Action":
		     {"e":[
			      {"n":"AutoReport","bv":"0","asm":"rw"}
				  ],
			  "bn":"Action"
			 },
		 "ver":1
		}
	},
	"commCmd":2055,
	"requestID":2001,
	"agentID":"0017000E40000000",
	"handlerName":"general",
	"sendTS":134515906
}}
```

After remove `{"susiCommData":{"data":`, we will pass below message to `WiseAgent`
```json
{"SenHub":
	{"SenData":
		{"e":[
			 {"n":"Temperature","v":0.000000},
		     {"n":"Humidity","v":56.000000},
			 {"n":"GPIO1","bv":0},
			 {"n":"GPIO2","bv":0}
			 ],
		 "bn":"SenData"
		},
	 "Info":
		{"e":[
			 {"n":"Name","sv":"123456789012345678901234567890","asm":"rw"},
		     {"n":"sw","sv":"1.0.00","asm":"r"},
			 {"n":"reset","bv":"0","asm":"rw"}
			 ],
		 "bn":"Info"
		},
	 "Net":
		{"e":[
			 {"n":"sw","sv":"1.0.00","asm":"r"},
			 {"n":"Neighbor","sv":"","asm":"r"},
			 {"n":"Health","v":"100.000000","asm":"r"}
			 ],
		 "bn":"Net"
	    },
	 "Action":
		{"e":[
			 {"n":"AutoReport","bv":"0","asm":"rw"}
		     ],
		 "bn":"Action"
		},
	 "ver":1
	}
}

```

* Noet: copy above JSON format to [JSON viewer](http://jsonviewer.stack.hu/) for checking JSON format

check [[Advantech IoT Sensor Format]] for data format detail 