After receiving [[Connectivity Update]] capability message from `WiseSnail`,

`IoTGWHandlerV2` remove `{"susiCommData":{"infoSpec":`, then pass this message to `WiseAgent
`

For example, 

we have below message from `WiseSnail` removing `{"susiCommData":{"infoSpec":`,
```json
{"susiCommData":{"data":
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
    },
    "commCmd":2055,
    "requestID":2001,
    "agentID":"0000080027549737",
    "handlerName":"general",
    "sendTS":160081021
}}
```

After remove `{"susiCommData":{"infoSpec":`, we will pass below message to `WiseAgent`
```json
{
"IoTGW":
    {"Ethernet":
        {"Ethernet0":
             {"Info":
                 {"e":
                     [
                         {"n":"SenHubList","sv":"","asm":"r"},
                         {"n":"Neighbor","sv":"","asm":"r"},
                         {"n":"Health","v":-1,"asm":"r"},
                         {"n":"Name","sv":"LAN0","asm":"r"},
                         {"n":"sw","sv":"1.4.5","asm":"r"},
                         {"n":"reset","bv":0,"asm":"r"}
                     ],
                  "bn":"Info"
                 },
              "bn":"0000080027549727",
              "ver":1
            },
         "bn":"Ethernet",
         "ver":1
        },
     "ver":1
    }
}
```

Noet: copy above JSON format to [JSON viewer](http://jsonviewer.stack.hu/) for checking JSON format