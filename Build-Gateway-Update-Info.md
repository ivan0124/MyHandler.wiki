* Build `SenHubList` value from all [[Linked-list]] nodes which are added in [[Add Sensor Hub Node ]] procedure.

`SenHubList` example message:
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