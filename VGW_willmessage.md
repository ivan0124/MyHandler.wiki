SensorHub `/cagent/admin/<devID>/willmessage` MQTT message example from `WiseSnail`:
```json
{"susiCommData":{"data":
{
"SenHub":
    {"SenData":
         {"e":[
                 {"n":"Temperature","v":1.000000},
                 {"n":"Humidity","v":57.000000},
                 {"n":"GPIO1","bv":0},
                 {"n":"GPIO2","bv":0}],
          "bn":"SenData"
         },
     "Info":
         {"e":[],
          "bn":"Info"
         },
     "Net":
         {"e":[],
          "bn":"Net"
         },
     "Action":
         {"e":[],
          "bn":"Action"
         },"ver":1
    }
},
"commCmd":2055,
"requestID":2001,
"agentID":"0017000E40000001",
"handlerName":"general",
"sendTS":160081031
}}
```
* Noet: copy above JSON format to [JSON viewer](http://jsonviewer.stack.hu/) for checking JSON format

check [[Advantech IoT Sensor Format]] for data format detail 