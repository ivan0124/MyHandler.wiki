
![result link](https://github.com/ivan0124/MyHandler/blob/master/image/IoTGWHandler_20160615_1.png)

<pre>
struct node
{
    char virtualGatewayDevID[18];
    char connectivityType[16];
    char connectivityDevID[18];
    char connectivitySensorHubList[1024];
    char connectivityNeighborList[1024];
    char* connectivityInfo;
    struct node *next;
};
</pre>

![result link](https://github.com/ivan0124/MyHandler/blob/master/image/handler_20160615_1.png)