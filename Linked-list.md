
![result link](https://github.com/ivan0124/MyHandler/blob/master/image/IoTGWHandler_20160615_1.png)

<pre>
struct node
{
    int nodeType;
    char virtualGatewayDevID[18];
    int virtualGatewayOSInfo;
    char connectivityType[16];
    char connectivityDevID[18];
    char connectivitySensorHubList[1024];
    char connectivityNeighborList[1024];
    char* connectivityInfo;
    char sensorHubDevID[18];
    struct node *next;
};
</pre>
