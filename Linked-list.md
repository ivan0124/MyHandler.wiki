
<pre>
struct node
{
    char virtualGatewayDevID[MAX_DEVICE_ID_LEN];
    char connectivityType[MAX_CONNECTIVITY_TYPE_LEN];
    char connectivityDevID[MAX_DEVICE_ID_LEN];
    char connectivitySensorHubList[1024];
    char connectivityNeighborList[1024];
    char* connectivityInfo;
    struct node *next;
};
</pre>