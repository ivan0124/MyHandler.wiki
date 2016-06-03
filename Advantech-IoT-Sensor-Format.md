####Advantech IoT Sensor Format follow the [Sensor Markup Language (SENML)](https://tools.ietf.org/html/draft-jennings-senml-08)

* Role Definition (`IoTGW`, `SenHub`, `Sen`)
<pre>
IoT Gateway (IoTGW)   : Advantech IoT Gateway Solution (ex: IDP UTX-3115, WISE-3310)
Sensor Hub  (SenHub)  : The ending unique device with sensors 
                            ( ex: wsn's sensor mote, sub-1g's sensor hub )
Sensor      (Sen)     : General sensor device (ex: Temperature, CO2, ...)
</pre>

* Data Type   (`type`)
<pre>
                   Range (Optional)
i  : Integrate        o 
b  : Bool             x 
d  : Decimal          o
e  : Enum             o
sv : String           o
h  : Hexadecimal      o
o  : octet-stream     o ( size/length of data )
</pre>
String example: {"n":"sw","sv":"1.0.0.1","asm":"r"}

* Access Mode (`asm`)
<pre>
rw : Read/Write
r  : Read-only
w  : Write-only 
</pre>
example: {"n":"Health","v":80,"asm":"r"}

* Health Status (`Health`) v: -100 ~ 100
<pre>
Good     :  above 80
Average  :  50 ~ 80
Bad      :  below 50
Off line :  -1
Fault	 :  -100
</pre>
example: {"n":"Health","v":80,"asm":"r"}

* Network Mesh (`Neighbor`, `Topology`)
<pre>
Neighbor : List devices which connect with this interface(connectivity) or SenHub
Topology : Interface(connectivity) list all network mesh information.
</pre>

* Standard Format (`st`)
<pre>
ipso
allseen
</pre>

* Extend Information (`exten`)
<pre>
exten: extend extra information in JSON format 
</pre> 

* Communication Type
<pre>
WSN          : Wireless Sensor Network                      
Zigbee       : Zigbee         
Ble          : Ble
Bt           : Bluetooth
3G           : 3G
WiFi         : WiFi
Sub-1G       : Sub-1G
USB          : USB
Power-line   : Power-line
Ethernet     : Ethernet
others       : other
</pre> 
[[Ethernet example]]