* Build `Gateway capability Info` from all [[Linked-list]] nodes which are added in [[Add Connectivity Info Node]] procedure.

`Gateway capability Info` example message:
***
```json
{"IoTGW":
{"Ethernet":
    {"Ethernet0":
	    {"Info":
		    {"e":[
			      {"n":"SenHubList","sv":"","asm":"r"},
				  {"n":"Neighbor","sv":"","asm":"r"},
				  {"n":"Name","sv":"Ethernet","asm":"r"}
				 ],
				 "bn":"Info"
		    },
			"bn":"0007080027549737",
			"ver":1
		},
	 "bn":"Ethernet",
	 "ver":1
	},
 "ver":1
}
}
```

* Noet: copy above JSON format to [JSON viewer](http://jsonviewer.stack.hu/) for checking JSON format

check [[Advantech IoT Sensor Format]] for data format detail 
