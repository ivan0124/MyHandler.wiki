![result link](https://github.com/ivan0124/MyHandler/blob/master/image/register_connectivity_capability_20160528.png)

connectivity capability topic example: [/cagent/admin/+/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/agentactionreq)

copy below JSON format to [JSON viewer](http://jsonviewer.stack.hu/)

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
         "Ethernet1":
             {"Info":
                 {"e":
                     [
                         {"n":"SenHubList","sv":"","asm":"r"},
                         {"n":"Neighbor","sv":"","asm":"r"},
                         {"n":"Health","v":-1,"asm":"r"},
                         {"n":"Name","sv":"LAN1","asm":"r"},
                         {"n":"sw","sv":"1.4.5","asm":"r"},
                         {"n":"reset","bv":0,"asm":"r"}
                     ],
                  "bn":"Info"
                 },
              "bn":"0000080027549728",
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