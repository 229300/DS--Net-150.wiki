**Tech Journal:** 

In this lab we used static routing to connect multiple networks across two routers.  The initial setup was simple because connecting **2960 Switches** to **PT Routers** isn’t difficult.  But before that I connect the PCs to the switches using FastEthernet.  Then, I name the switches according to the lab.  After that I connect the switches to their respective routers.  Now I can assign the Gateways and Host IP addresses to the PCs and routers.  For the gateways I used the first usables of each network to configure the PCs.  There were four different networks and their addresses were: **154.103.16.0, 154.103.18.0, 154.103.19.0, and 154.103.19.128**.  I also used many of the past labs to help with this one.  I used **7-1** to review a table I had previously created to help with this one.  I used **9-1** to see the config tab and the ip routes in **R1, R2, and R3** to understand how the connections are made.  I also used similar IP addresses for the routers, which were: **10.10.50.1** and **10.10.50.2** meaning the Network for them is **10.10.50.0**.  Then I use **Serial DTE** this time to connect the routers.  And I assign the IPs with the Subnet mask being 255.255.255.0.  And after observing 9-1 I figured out the table and grasped a little bit better understanding of static routing.

**West Router-**


**Router(config)#ip route 154.103.19.128 255.255.255.192 10.10.50.2**

**Router(config)#ip route 154.103.19.0 255.255.255.128 10.10.50.2**

**East Router-**


**Router(config)#ip route 154.103.16.0 255.255.254.0 10.10.50.1**

**Router(config)#ip route 154.103.18.0 255.255.255.0 10.10.50.1**
