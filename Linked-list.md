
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