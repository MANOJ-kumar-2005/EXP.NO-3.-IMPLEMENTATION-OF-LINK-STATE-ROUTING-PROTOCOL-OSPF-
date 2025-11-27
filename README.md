# EXP.NO-3.-IMPLEMENTATION-OF-LINK-STATE-ROUTING-PROTOCOL-OSPF-
# AIM:

~~~
 To connect computers in multiple networks using Open Shortest Path First Routing Protocol and to verify the connectivity between computers.
~~~
# EQUIPMENTS REQUIRED:
S.NO|	NAME|	QUANTITY|
|-----|------|---------|
1|	Desktop computer	|4|
2|	Cisco 1800 router|	2|
3|	DCE–DTE cable|	1|
4	|Cisco 2900 switch|	2|
5	|CAT 6 patch cable	|6|
6|	Console cable|	2|

# IP ASSIGNMENT:

NAME|	IP ADDRESS	|SUBNET MASK|	NETWORK ID|	CLASS|	GATEWAY|
|-----|-----------|-------------|----------|-------|--------|
|PC0	|192.168.0.1|	255.255.255.0|	192.168.0.0|	C|	192.168.0.200|
|PC1	|192.168.0.2|	255.255.255.0|	192.168.0.0	|C|	192.168.0.200|
|PC2	|192.168.2.1	|255.255.255.0	|192.168.2.0	|C|	192.168.1.200|
|PC3|	192.168.2.2	|255.255.255.0|	192.168.2.0|	C|	192.168.1.200|
|Router0\F0/0	|192.168.0.200	|255.255.255.0|	192.168.0.0	|C	|
|Router0\SERIAL2/0	|192.168.1.1|	255.255.255.0|	192.168.1.0|	C|	
|Router1\F0/0|	192.168.2.200	|255.255.255.0	|192.168.2.0	|C	|
|Router1\SERIAL2/0|	192.168.1.2|	255.255.255.0	|192.168.1.0|	C|	
# NETWORK DIAGRAM:

<img width="811" height="496" alt="image" src="https://github.com/user-attachments/assets/d6219296-0a2b-4d0f-84ea-a193cfa966cc" />

# PROCEDURE:
~~~
STEP 1: Open a Packet Tracer Software. 
STEP 2: Drag two 2900 Switches, two Cisco 1800 Routers, four PC Terminals from tool bar 
and drop it in work area. 
STEP 3: Connect all the PC Terminals and Routers through Switches as shown in the network 
diagram using CAT 6 Patch cables. 
STEP 4: Configure IP address and Gateway in all PC Terminals. 
STEP 5: Configure Delhi router IP address, save configuration and restart Delhi router. 
STEP 6: Configure Chennai router IP address, save configuration and restart Chennai router. 
STEP 7: Check the connectivity between the computers in network. 
STEP 8: Configure OSPF in Delhi router, Save configuration and restart Delhi router. 
STEP 9: Configure OSPF in Chennai router, Save configuration and restart Chennai router. 
STEP 10: Verify the connectivity between PC Terminals in different networks using Ping 
command. 
STEP 11: Check the routing table in Delhi router and Chennai router using show ip route
~~~
# commandROUTER CONFIGURATION:
~~~
OSPF Configuration Steps 
Router0> enable 
Router0# configure terminal 
Router0(config)# interface FastEthernet0/0 
Router0(config-if)# ip address 192.168.1.1 255.255.255.0 
Router0(config-if)# no shutdown 
Router0(config-if)# exit 
Router0(config)# interface Serial2/0 
Router0(config-if)# ip address 192.168.2.1 255.255.255.0 
Router0(config-if)# clock rate 64000 
Router0(config-if)# no shutdown 
Router0(config-if)# exit 
Router0(config)# router ospf 1 
Router0(config-router)# router-id 1.1.1.1 
Router0(config-router)# network 192.168.1.0 0.0.0.255 area 0 
Router0(config-router)# network 192.168.2.0 0.0.0.255 area 0 
Router0(config-router)# exit 
Router0# write memory 
Router1> enable 
Router1# configure terminal 
Router1(config)# interface FastEthernet0/0 
Router1(config-if)# ip address 192.168.3.1 255.255.255.0 
Router1(config-if)# no shutdown 
Router1(config-if)# exit 
Router1(config)# interface Serial2/0 
Router1(config-if)# ip address 192.168.2.2 255.255.255.0 
Router1(config-if)# no shutdown 
Router1(config-if)# exit 
Router1(config)# router ospf 1 
Router1(config-router)# router-id 2.2.2.2 
Router1(config-router)# network 192.168.3.0 0.0.0.255 area 0 
Router1(config-router)# network 192.168.2.0 0.0.0.255 area 0 
Router1(config-router)# exit 
Router1# write memory 
Verifying the Configuration
~~~
After configuring both routers, you can verify the OSPF configuration:

1.Check OSPF Neighbors on Router0: Router0# show ip ospf neighbor

# OUTPUT

<img width="803" height="525" alt="image" src="https://github.com/user-attachments/assets/cffee6b6-dae3-45b2-aa12-a70ac828dbcb" />

<img width="809" height="541" alt="image" src="https://github.com/user-attachments/assets/b6b638fe-de06-4449-aa5e-665f0a823654" />

# RESULT:
~~~
Thus the computers in multiple networks using Open Shortest Path First Routing Protocol is 
connected and the connectivity between the computers is verified.
~~~
