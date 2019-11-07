Welcome to the net-150 wiki!

connecting to pi:  we did a direct connection, but if it does not immediately show up unplug and plug the pi back in

changing pi IP:  go to the wifi symbol and go to the second drop down menu and select etho0

ICMP: the protocol that pings run on

in wire shark you can search for a certain type of protocol (like ICMP)

to open admin cmmd prompt in windows pres Windows Key-x then "a"

"ipconfig" for IP's and "ipconfig /all" for mac addresses, for linux its "ifconfig" and "ifconfig -a"

8.8.8.8 is a safe ping to see if you can ping outside your layer 3

to add text in packet tracer it is the paper looking thing in the top right of the menu

all menus for new devices are in the bottom.

you have to turn off devices to change the physical parts

you need to turn on each fast Ethernet port on a router

to save the router ip's and things go to the config tab and save NVRAM

simulation mode lets you see what each packet is doing and can be used as a mini wireshark for some purposes

usually just using the lightning bolt looking symbol for wires is the best option

the best all round router is the PT because you can easily add physical things and there are a lot of slots

to let pc's ping routers on another lan that are connected get rid of another layer of the subnet mask  

make sure that all the Ip's make sense to you and anyone else, try and use 1 for the router ending

***

**to set up a router on a stick**
* config terminal
* interface (port connecting to router)
*switchport trunk native vlan 10
*switchport nonegotiate
*exit

make sure that all the pc's are on the right subnet and that they are connected the right port

Vlan's only need a vlan name and number

to change to trunk or access just go to the config tab of the router and select the port you want and it is one of the drop down menus

**show ip route** shows all the routes on a router, used through router CLI

***

**to setup a rip router**
*config terminal
*router rip
*version 2
*network (the network ip for at least 2 networks)

***


**static routing**
**to add a static route**
*config
*config terminal
*ip route network address, subnet mask, next hop(the port)

make sure that the network address is not the on that the port is on, and then next hop will not be either
