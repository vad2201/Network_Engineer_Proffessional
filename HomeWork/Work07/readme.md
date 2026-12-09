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
