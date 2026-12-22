#  BGP. Фильтрация

#  Цель:
настроить фильтрацию в офисах Москва и С.-Петербург.

###  Задание:
  1. Настроить фильтрацию в офисе Москва так, чтобы не появилось транзитного трафика(As-path).
  2. Настроить фильтрацию в офисе С.-Петербург так, чтобы не появилось транзитного трафика(Prefix-list).
  3. Настроить провайдера Киторн так, чтобы в офис Москва отдавался только маршрут по умолчанию.
  4. Настроить провайдера Ламас так, чтобы в офис Москва отдавался только маршрут по умолчанию и префикс офиса С.-Петербург.
  5. Все сети в лабораторной работе должны иметь IP связность.
  6. План работы и изменения зафиксированы в документации.

![Схема лабораторной работы](СхемаДЗ.png)

####  1. Настроить фильтрацию в офисе Москва так, чтобы не появилось транзитного трафика(As-path).
Для того, чтобы не было транзитного трафика, настраиваем на R14 и R15 фильтр-лист
```
R14(config)#ip as-path access-list 1 permit ^$
R14(config)#router bgp 1001
R14(config-router)#neighbor 20.20.0.129 filter-list 1 out
R15(config)#ip as-path access-list 1 permit ^$
R15(config)#router bgp 1001
R15(config-router)#neighbor 20.20.0.137 filter-list 1 out
```
####  2. Настроить фильтрацию в офисе С.-Петербург так, чтобы не появилось транзитного трафика(Prefix-list).
```
R18(config)#ip prefix-list SPB seq 10 permit 20.20.0.32/27 le 32
R18(config)#ip prefix-list SPB seq 20 permit 192.168.0.39/32
R18(config)#router bgp 2042
R18(config-router)#neighbor 20.20.0.213 prefix-list SPB out
R18(config-router)#neighbor 20.20.0.237 prefix-list SPB out
```
####  3. Настроить провайдера Киторн так, чтобы в офис Москва отдавался только маршрут по умолчанию.
```
R22(config)#ip prefix-list Default seq 10 Permit 0.0.0.0/0
R22(config)#router bgp 101
R22(config-router)#neighbor 20.20.0.130 default-originate
R22(config-router)# neighbor 20.20.0.130 prefix-list Default out
```
####  4. Настроить провайдера Ламас так, чтобы в офис Москва отдавался только маршрут по умолчанию и префикс офиса С.-Петербург.
```
R21(config)#router bgp 301
R21(config-router)#neighbor 20.20.0.138 default-originate
R21(config-router)#neighbor 20.20.0.138 soft-reconfiguration inbound
R21(config-router)#neighbor 20.20.0.138 filter-list 1 out
R21(config-router)#exit
R21(config)#ip as-path access-list 1 permit _2042$
```






