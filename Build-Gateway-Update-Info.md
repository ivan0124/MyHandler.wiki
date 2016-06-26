* Build `SenHubList` value from all [[Linked-list]] nodes which are added in [[Add Sensor Hub Node ]] procedure.

`SenHubList` example message, value is `0017000E40000000,0017000E40000001`:
***
```json
{"IoTGW":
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
}

```

* Noet: copy above JSON format to [JSON viewer](http://jsonviewer.stack.hu/) for checking JSON format

check [[Advantech IoT Sensor Format]] for data format detail 