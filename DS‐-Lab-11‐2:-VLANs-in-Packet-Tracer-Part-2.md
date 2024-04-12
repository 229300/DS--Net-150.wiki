**Tech Journal:**

In this lab I used the completed version of the starter pack from **11-1**. Since everything was setup except for the router I was mostly good to go.  I just had to connect the router to the **3rd floor switch**.  The first step was to connect the router and switch using **Copper Straight-Through** wire.  The instructions said connect **FastEthernet0/0** to **GigabitEthernet0/1**.  I had already used it though so I used **GigabitEthernet0/2**, changed it to trunk with **VLAN 10, 20, and 30**.  After connecting the 3rd floor switch to the router I go into the router and setup the VLANs.   I assign the Names: **ENG, MKT, and ACT**.  Along with their numbers 10, 20, and 30.  This is where I got confused because the directions stated that there was an error in the commands.  The lab still worked perfectly fine and smooth after using the last lines of command.  They were: 

**config t**

**interface FastEthernet0/0.10**

**no encapsulation dot1Q 10 native**

**encapsulation dot1Q 10**

**ip address 192.168.10.1 255.255.255.0**
