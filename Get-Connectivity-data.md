* Step1: `IoTGWHandlerV2` check if the `handlerName` is `IoTGW` and `commCmd` is `523`
* Step2: `IoTGWHandlerV2` change topic `devID` to `virtual gateway device ID` by search [[Linked-list]].

* Step3: replace topic `devID` with `virtual gateway device ID`, then publish `WiseAgent`'s topic message [/cagent/admin/\<devID\>/agentcallbackreq](https://github.com/ivan0124/MyHandler/wiki/Get_connectivity_data_agentcallbackreq) to `WiseSnail` to get data value.

* Step4: After receiving [/cagent/admin/\<devID\>/agentactionreq](https://github.com/ivan0124/MyHandler/wiki/Get_connectivity_data_agentactionreq), send `command` and `content` to `WiseAgent`.

For example:

Step1: `IoTGWHandlerV2` receive topic `/cagent/admin/0000080027549749/agentcallbackreq` from `WiseAgent`

Step2: `IoTGWHandlerV2` check topic message if the `handlerName` is `IoTGW` `commCmd` is `523`

![result link](https://github.com/ivan0124/MyHandler/blob/master/image/20160616_pic_14.png)

Step3: `IoTGWHandlerV2` using `connectivity device ID` to search [[Linked-list]] and find out `virtual gateway device ID`.

Then replace `devID` in topic and publish to `WiseSnail`. (ex: `/cagent/admin/0000000E40ABCDEF/agentcallbackreq`)

![result link](https://github.com/ivan0124/MyHandler/blob/master/image/20160616_pic_10.png)

Step4: `IoTGWHandlerV2` receive feedback topic message from `WiseSnail` (ex: `/cagent/admin/0000000E40ABCDEF/agentactionreq`).

Then repack `command` and `content` to `WiseAgent`

![result link](https://github.com/ivan0124/MyHandler/blob/master/image/20160616_pic_6.png)