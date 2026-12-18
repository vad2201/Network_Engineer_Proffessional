#  iBGP

#  Цель:
настроить iBGP в офисе Москва и в сети провайдера Триада для обеспечения полной IP-связности всех сетей.

###  Задание:
  1. Настроите iBGP в офисом Москва между маршрутизаторами R14 и R15.
  2. Настроите iBGP в провайдере Триада, с использованием RR.
  3. Настройте офиса Москва так, чтобы приоритетным провайдером стал Ламас.
  4. Настройте офиса С.-Петербург так, чтобы трафик до любого офиса распределялся по двум линкам одновременно.
  5. Все сети в лабораторной работе должны иметь IP связность.

![Схема лабораторной работы](СхемаДЗ.png)

####  1. Настроите iBGP в офисом Москва между маршрутизаторами R14 и R15.
После настройки eBGP конфигурация router bgp 1001 на маршрутизаторе R14 выглядит следующим образом:
```
router bgp 1001
 bgp router-id 192.168.0.3
 bgp log-neighbor-changes
 network 20.20.0.0 mask 255.255.255.224
 network 20.20.0.4 mask 255.255.255.252
 network 20.20.0.8 mask 255.255.255.252
 network 20.20.0.16 mask 255.255.255.252
 network 20.20.0.240 mask 255.255.255.252
 neighbor 20.20.0.129 remote-as 101
```
Добавляем настройки iBGP
```
R14(config-router)#neighbor 20.20.0.242 remote-as 1001
R14(config-router)#neighbor 20.20.0.242 update-source Loopback0
```
После настройки eBGP конфигурация router bgp 1001 на маршрутизаторе R15 выглядит следующим образом:
```
router bgp 1001
 bgp router-id 192.168.0.2
 bgp log-neighbor-changes
 network 20.20.0.0 mask 255.255.255.224
 network 20.20.0.12 mask 255.255.255.252
 network 20.20.0.20 mask 255.255.255.252
 network 20.20.0.24 mask 255.255.255.252
 network 20.20.0.240 mask 255.255.255.252
 neighbor 20.20.0.137 remote-as 301
```
Добавляем настройки iBGP
```
R15(config-router)#neighbor 20.20.0.241 remote-as 1001
R15(config-router)#neighbor 20.20.0.241 update-source Loopback0
```
####   2. Настроите iBGP в провайдере Триада, с использованием RR.
Назначим маршрутизатору R23 роль Route Reflector
После настройки eBGP конфигурация router bgp 520 на маршрутизаторе R23 выглядит следующим образом:
```
router bgp 520
bgp router-id 192.168.0.97
bgp log-neighbor-changes
network 20.20.0.192 mask 255.255.255.192
network 20.20.0.196 mask 255.255.255.252
network 20.20.0.200 mask 255.255.255.252
network 20.20.0.204 mask 255.255.255.252
neighbor 20.20.0.198 remote-as 101
```
Донастроим его как RR
```
R23(config-router)#bgp cluster-id 192.168.0.97
R23(config-router)#bgp client-to-client reflection
R23(config-router)#network 192.168.0.97 mask 255.255.255.255
R23(config-router)#neighbor 192.168.0.99 remote-as 520
R23(config-router)#neighbor 192.168.0.99 update-source Loopback0
R23(config-router)#neighbor 192.168.0.99 route-reflector-client
R23(config-router)#neighbor 192.168.0.100 remote-as 520
R23(config-router)#neighbor 192.168.0.100 update-source Loopback0
R23(config-router)##neighbor 192.168.0.100 route-reflector-client
```
Назначим R24 iBGP клиентом
```
R24(config-router)#network 192.168.0.99 mask 255.255.255.255
R24(config-router)#neighbor 192.168.0.97 remote-as 520
R24(config-router)#neighbor 192.168.0.97 update-source Loopback0
R24(config-router)# neighbor 192.168.0.97 next-hop-self
```
Назначим R25 iBGP клиентом
```
R25(config-router)#router bgp 520
R25(config-router)# bgp router-id 192.168.0.98
R25(config-router)# bgp log-neighbor-changes
R25(config-router)# network 20.20.0.192 mask 255.255.255.192
R25(config-router)# network 20.20.0.204 mask 255.255.255.252
R25(config-router)# network 20.20.0.220 mask 255.255.255.252
R25(config-router)# network 20.20.0.224 mask 255.255.255.252
R25(config-router)# network 20.20.0.228 mask 255.255.255.252
R25(config-router)#network 192.168.0.98 mask 255.255.255.255
R25(config-router)#neighbor 192.168.0.97 remote-as 520
R25(config-router)#neighbor 192.168.0.97 update-source Loopback0
R25(config-router)#neighbor 192.168.0.97 next-hop-self
```
Назначим R26 iBGP клиентом
```
R26(config-router)#network 192.168.0.100 mask 255.255.255.255
R26(config-router)#neighbor 192.168.0.97 remote-as 520
R26(config-router)#neighbor 192.168.0.97 update-source Loopback0
R26(config-router)# neighbor 192.168.0.97 next-hop-self
```

####   3. Настройте офиса Москва так, чтобы приоритетным провайдером стал Ламас.
Проверяем работу перед настройкой
```
R14#trace 20.20.0.238
Type escape sequence to abort.
Tracing the route to 20.20.0.238
VRF info: (vrf in name/id, vrf out name/id)
  1 20.20.0.129 1 msec 0 msec 0 msec
  2 20.20.0.197 [AS 520] 1 msec 0 msec 1 msec
  3 20.20.0.202 [AS 520] 0 msec 1 msec 0 msec
  4  *  *  *
  5 20.20.0.238 [AS 520] 2 msec *  3 msec
```
Для настройки используем изменение свойства LOCAL_PREF.
Создаем route-map и вешаем его на вход соседа
```
R15(config)#route-map Lamas-In permit 10
R15(config-route-map)#set local-preference 200
R15(config)#router bgp 1001
R15(config-router)# neighbor 20.20.0.137 route-map Lamas-In in
```
Проверяем работу после введения правила
```
R14#trace 20.20.0.238
Type escape sequence to abort.
Tracing the route to 20.20.0.238
VRF info: (vrf in name/id, vrf out name/id)
  1 20.20.0.242 1 msec 0 msec 0 msec
  2 20.20.0.137 0 msec 1 msec 0 msec
  3 20.20.0.209 [AS 301] 0 msec 1 msec 0 msec
  4  *  *  *
  5 20.20.0.238 [AS 520] 3 msec *  4 msec
```

####   4. Настройте офиса С.-Петербург так, чтобы трафик до любого офиса распределялся по двум линкам одновременно.
Проверяем как ходит трафик до настройки, выберем маршрутизатор R23.
```
R18#sh ip ro bgp
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2
       i - IS-IS, su - IS-IS summary, L1 - IS-IS level-1, L2 - IS-IS level-2
       ia - IS-IS inter area, * - candidate default, U - per-user static route
       o - ODR, P - periodic downloaded static route, H - NHRP, l - LISP
       a - application route
       + - replicated route, % - next hop override

Gateway of last resort is not set

      20.0.0.0/8 is variably subnetted, 26 subnets, 3 masks
B        20.20.0.4/30 [20/0] via 20.20.0.213, 00:00:49
B        20.20.0.8/30 [20/0] via 20.20.0.213, 00:00:49
B        20.20.0.12/30 [20/0] via 20.20.0.213, 00:00:49
B        20.20.0.16/30 [20/0] via 20.20.0.213, 00:00:49
B        20.20.0.20/30 [20/0] via 20.20.0.213, 00:00:49
B        20.20.0.24/30 [20/0] via 20.20.0.213, 00:00:49
B        20.20.0.128/30 [20/0] via 20.20.0.213, 00:00:49
B        20.20.0.132/30 [20/0] via 20.20.0.213, 00:00:49
B        20.20.0.136/29 [20/0] via 20.20.0.213, 00:00:49
B        20.20.0.196/30 [20/0] via 20.20.0.213, 00:00:49
B        20.20.0.200/30 [20/0] via 20.20.0.213, 00:00:49
B        20.20.0.204/30 [20/0] via 20.20.0.213, 00:00:49
B        20.20.0.208/30 [20/0] via 20.20.0.213, 00:00:49
B        20.20.0.216/30 [20/0] via 20.20.0.213, 00:00:49
B        20.20.0.220/30 [20/0] via 20.20.0.213, 00:00:49
B        20.20.0.232/30 [20/0] via 20.20.0.213, 00:00:49
B        20.20.0.240/30 [20/0] via 20.20.0.213, 00:00:49
      192.168.0.0/24 is variably subnetted, 13 subnets, 3 masks
B        192.168.0.2/32 [20/0] via 20.20.0.213, 00:00:49
B        192.168.0.3/32 [20/0] via 20.20.0.213, 00:00:49
B        192.168.0.4/32 [20/0] via 20.20.0.213, 00:00:49
B        192.168.0.5/32 [20/0] via 20.20.0.213, 00:00:49
B        192.168.0.6/32 [20/0] via 20.20.0.213, 00:00:49
B        192.168.0.12/32 [20/0] via 20.20.0.213, 00:00:49
B        192.168.0.97/32 [20/0] via 20.20.0.213, 00:00:49
B        192.168.0.99/32 [20/0] via 20.20.0.213, 00:00:49
B        192.168.0.100/32 [20/0] via 20.20.0.213, 00:00:49
B        192.168.0.129/32 [20/0] via 20.20.0.213, 00:00:49
B     192.168.1.0/24 [20/0] via 20.20.0.213, 00:00:49
B     192.168.2.0/24 [20/0] via 20.20.0.213, 00:00:49
      192.168.100.0/24 is variably subnetted, 2 subnets, 2 masks
B        192.168.100.0/24 [20/0] via 20.20.0.213, 00:00:49
B        192.168.100.0/27 [20/0] via 20.20.0.213, 00:00:49
```
Настраиваем на R18 multipath.
```
R18(config)#router bgp 2042
R18(config-router)#bgp bestpath as-path multipath-relax
R18(config-router)#maximum-paths 2
```
Проверяем как ходит трафик после настройки.
```
R18#sh ip route bgp
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2
       i - IS-IS, su - IS-IS summary, L1 - IS-IS level-1, L2 - IS-IS level-2
       ia - IS-IS inter area, * - candidate default, U - per-user static route
       o - ODR, P - periodic downloaded static route, H - NHRP, l - LISP
       a - application route
       + - replicated route, % - next hop override

Gateway of last resort is not set

      20.0.0.0/8 is variably subnetted, 26 subnets, 3 masks
B        20.20.0.4/30 [20/0] via 20.20.0.237, 00:13:36
                      [20/0] via 20.20.0.213, 00:13:36
B        20.20.0.8/30 [20/0] via 20.20.0.237, 00:13:36
                      [20/0] via 20.20.0.213, 00:13:36
B        20.20.0.12/30 [20/0] via 20.20.0.237, 00:13:36
                       [20/0] via 20.20.0.213, 00:13:36
B        20.20.0.16/30 [20/0] via 20.20.0.237, 00:13:36
                       [20/0] via 20.20.0.213, 00:13:36
B        20.20.0.20/30 [20/0] via 20.20.0.237, 00:13:36
                       [20/0] via 20.20.0.213, 00:13:36
B        20.20.0.24/30 [20/0] via 20.20.0.237, 00:13:36
                       [20/0] via 20.20.0.213, 00:13:36
B        20.20.0.128/30 [20/0] via 20.20.0.237, 00:13:36
                        [20/0] via 20.20.0.213, 00:13:36
B        20.20.0.132/30 [20/0] via 20.20.0.237, 00:13:36
                        [20/0] via 20.20.0.213, 00:13:36
B        20.20.0.136/29 [20/0] via 20.20.0.237, 00:13:36
                        [20/0] via 20.20.0.213, 00:13:36
B        20.20.0.196/30 [20/0] via 20.20.0.237, 00:13:36
                        [20/0] via 20.20.0.213, 00:13:36
B        20.20.0.200/30 [20/0] via 20.20.0.237, 00:13:36
                        [20/0] via 20.20.0.213, 00:13:36
B        20.20.0.204/30 [20/0] via 20.20.0.237, 00:13:36
                        [20/0] via 20.20.0.213, 00:13:36
B        20.20.0.208/30 [20/0] via 20.20.0.237, 00:13:36
                        [20/0] via 20.20.0.213, 00:13:36
B        20.20.0.216/30 [20/0] via 20.20.0.237, 00:13:36
                        [20/0] via 20.20.0.213, 00:13:36
B        20.20.0.220/30 [20/0] via 20.20.0.237, 00:13:36
                        [20/0] via 20.20.0.213, 00:13:36
B        20.20.0.232/30 [20/0] via 20.20.0.237, 00:13:36
                        [20/0] via 20.20.0.213, 00:13:36
B        20.20.0.240/30 [20/0] via 20.20.0.237, 00:13:36
                        [20/0] via 20.20.0.213, 00:13:36
      192.168.0.0/24 is variably subnetted, 13 subnets, 3 masks
B        192.168.0.2/32 [20/0] via 20.20.0.237, 00:13:36
                        [20/0] via 20.20.0.213, 00:13:36
B        192.168.0.3/32 [20/0] via 20.20.0.237, 00:13:36
                        [20/0] via 20.20.0.213, 00:13:36
B        192.168.0.4/32 [20/0] via 20.20.0.237, 00:13:36
                        [20/0] via 20.20.0.213, 00:13:36
B        192.168.0.5/32 [20/0] via 20.20.0.237, 00:13:36
                        [20/0] via 20.20.0.213, 00:13:36
B        192.168.0.6/32 [20/0] via 20.20.0.237, 00:13:36
                        [20/0] via 20.20.0.213, 00:13:36
B        192.168.0.12/32 [20/0] via 20.20.0.237, 00:13:36
                         [20/0] via 20.20.0.213, 00:13:36
B        192.168.0.97/32 [20/0] via 20.20.0.237, 00:13:36
                         [20/0] via 20.20.0.213, 00:13:36
B        192.168.0.99/32 [20/0] via 20.20.0.237, 00:13:36
                         [20/0] via 20.20.0.213, 00:13:36
B        192.168.0.100/32 [20/0] via 20.20.0.237, 00:13:36
                          [20/0] via 20.20.0.213, 00:13:36
B        192.168.0.129/32 [20/0] via 20.20.0.237, 00:13:36
                          [20/0] via 20.20.0.213, 00:13:36
B     192.168.1.0/24 [20/0] via 20.20.0.237, 00:13:36
                     [20/0] via 20.20.0.213, 00:13:36
B     192.168.2.0/24 [20/0] via 20.20.0.237, 00:13:36
                     [20/0] via 20.20.0.213, 00:13:36
      192.168.100.0/24 is variably subnetted, 2 subnets, 2 masks
B        192.168.100.0/24 [20/0] via 20.20.0.237, 00:13:36
                          [20/0] via 20.20.0.213, 00:13:36
B        192.168.100.0/27 [20/0] via 20.20.0.237, 00:13:36
                          [20/0] via 20.20.0.213, 00:13:36
```
####  1. Проверим связанность подсистем
Для отправной точки возьмем маршрутизатор R14
```
R14#ping 20.20.0.198
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 20.20.0.198, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/1/1 ms
R14#ping 20.20.0.210
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 20.20.0.210, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/1/1 ms
R14#ping 20.20.0.201
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 20.20.0.201, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/1/1 ms
R14#ping 20.20.0.214
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 20.20.0.214, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/1/1 ms
```
Из Москвы доступны подсистемы Киторн, Ламас, Триада, Санкт-Петербург.
