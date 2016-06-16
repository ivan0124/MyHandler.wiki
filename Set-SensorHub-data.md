* Step1: `IoTGWHandlerV2` check if the `handlrName` is `SenHub` and `commCmd` is `525`
* Step2: `IoTGWHandlerV2` publish `WiseAgent`'s topic message [/cagent/admin/\<devID\>/agentcallbackreq](https://github.com/ivan0124/MyHandler/wiki/Set_SensorHub_data_agentcallbackreq) to `WiseSnail` to set data value.

* Step3: After receiving [/cagent/admin/\<devID\>/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/Set_SensorHub_data_agentactionreq), send `command` and `content` to `WiseAgent`.

For example:

Step1: `IoTGWHandlerV2` receive topic `/cagent/admin/0017000E40000000/agentcallbackreq` from `WiseAgent`

Step2: `IoTGWHandlerV2` check topic message if the `handlrName` is `SenHub` and `commCmd` is `525`.

![result link](https://github.com/ivan0124/MyHandler/blob/master/image/20160616_pic_11.png)

Step3: `IoTGWHandlerV2` pass `WiseAgetn`'s topic message to `WiseSnail` without any change.

Step4: `IoTGWHandlerV2` receive feedback topic message `/cagent/admin/0017000E40000000/agentactionreq` from `WiseSnail`, 

then repack `command` and `content` to `WiseAgent`

![result link](https://github.com/ivan0124/MyHandler/blob/master/image/20160616_pic_12.png)