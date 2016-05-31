* After receiving [[Connectivity register]] capability message from `WiseSnail`,

`IoTGWHandlerV2` remove `{"susiCommData":{"infoSpec":`, then pass this message to `WiseAgent
`

For example, 

we have below message from `WiseSnail` removing `{"susiCommData":{"infoSpec":`,
```json
{"susiCommData":{"infoSpec":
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

* Noet: copy above JSON format to [JSON viewer](http://jsonviewer.stack.hu/) for checking JSON format

check [[Advantech IoT Sensor Format]] for data format detail 