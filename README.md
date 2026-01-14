# Routing-BGP
router 1 
Router1> enable
Router1# configure terminal
Router1(config)# router bgp 65001
Router1(config-router)# neighbor 10.10.10.2 remote-as 65002
Router1(config-router)# network 192.168.1.0 mask 255.255.255.0
Router1(config-router)# exit

router 2 
Router2> enable
Router2# configure terminal
Router2(config)# router bgp 65002
Router2(config-router)# neighbor 10.10.10.1 remote-as 65001
Router2(config-router)# network 192.168.2.0 mask 255.255.255.0
Router2(config-router)# exit
