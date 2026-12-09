### Проект:
Тема: "Построение сети распределённой компании: головной офис + филиалы."

### Цель:
Цель: Использовать в своей работе следующие протоколы и технологии: IP SLA, OSPF, IS-IS, EIGRP, BGP, NAT, NTP, MPLS, IPSEC over DMVPN с использование CA и сертификатов.

### Задание:
1. На маршрутизаторе R9 настроить IP SLA c маршрутизаторами R4 и R5.
2. Настроить OSPF между маршрутизаторами R1, R2, R3.
3. Настроить IS-IS между маршрутизаторами R6, R7, R8.
4. Настроить EIGRP между маршрутизаторами R12, R13, R14.
5. Настроить BGP между маршрутизаторами R2, R3, R4, R5, R6, R9, R12.
6. Настроить NAT на маршрутизаторе R6.
7. Настроить сервер NTP на маршрутизаторе R1.
8. Настроить MPLS между маршрутизаторами R1, R2, R3.
9. Настроить центр сертификации (CA) на маршрутизаторе R1. Настроить IPSEC over DMVPN на маршрутизаторах R2, R6, R9, R12 с использование сертификатов полученных у CA. 

### Общая таблица сетевых адресов на интерфейсах.
| наименование | интерфейс | ip address      | Сеть

| R1           | e0/0      | 10.10.1.1/24    | 10.10.1.0/24

| R1           | e0/1      | 10.10.2.1/24    | 10.10.2.0/24

| R1           | lo0       | 1.1.1.1/24      | 1.1.1.0/24 

| R2           | e0/0      | 10.10.1.2/24    | 10.10.1.0/24

| R2           | e0/1      | 10.10.3.1/24    | 10.10.3.0/24

| R2           | e0/2      | 10.10.4.1/24    | 10.10.4.0/24 

| R2           | lo0       | 2.1.1.1/24      | 2.1.1.0/24 

| R2           | Tun26912  | 10.10.200.1     | 

| R3           | e0/0      | 10.10.2.2/24    | 10.10.2.0/24

| R3           | e0/1      | 10.10.3.2/24    | 10.10.3.0/24

| R3           | e0/2      | 10.10.5.1/24    | 10.10.5.0/24 

| R3           | lo0       | 3.1.1.1/24      | 3.1.1.0/24 

| R4           | e0/0      | 10.10.4.2/24    | 10.10.4.0/24

| R4           | e0/1      | 10.10.8.1/24    | 10.10.8.0/24

| R4           | e0/2      | 10.10.6.1/24    | 10.10.6.0/24 

| R5           | e0/0      | 10.10.5.2/24    | 10.10.5.0/24

| R5           | e0/1      | 10.10.9.1/24    | 10.10.9.0/24

| R5           | e0/2      | 10.10.7.1/24    | 10.10.7.0/24 

| R6           | e0/0      | 10.10.8.2/24    | 10.10.8.0/24

| R6           | e0/1      | 172.168.2.1/24  | 172.168.2.0/24

| R6           | e0/2      | 172.168.1.1/24  | 172.168.1.0/24

| R6           | Tun26912  | 10.10.200.2     | 

| R7           | e0/0      | 172.168.1.2/24  | 172.168.1.0/24

| R7           | e0/1      | 172.168.3.1/24  | 172.168.3.0/24 

| R8           | e0/0      | 172.168.2.2/24  | 172.168.2.0/24

| R8           | e0/1      | 172.168.3.2/24  | 172.168.3.0/24 

| R9           | e0/0      | 10.10.6.2/24    | 10.10.6.0/24

| R9           | e0/1      | 10.10.7.2/24    | 10.10.7.0/24

| R9           | e0/2      | 10.10.10.1/24   | 10.10.10.0/24 

| R9           | e0/3      | 10.10.11.1/24   | 10.10.11.0/24 

| R9           | Tun26912  | 10.10.200.3     | 

| R10          | e0/0      | 10.10.10.2/24   | 10.10.10.0/24

| R10          | e0/1      | 10.10.12.1/24   | 10.10.12.0/24

| R11          | e0/0      | 10.10.11.2/24   | 10.10.11.0/24

| R11          | e0/1      | 10.10.12.2/24   | 10.10.12.0/24

| R12          | e0/0      | 10.10.9.2/24    | 10.10.9.0/24

| R12          | e0/1      | 10.10.13.1/24   | 10.10.13.0/24 

| R12          | e0/2      | 10.10.14.1/24   | 10.10.14.0/24 

| R12          | Tun26912  | 10.10.200.4     | 

| R13          | e0/0      | 10.10.13.2/24   | 10.10.13.0/24

| R13          | e0/1      | 10.10.15.1/24   | 10.10.15.0/24

| R14          | e0/0      | 10.10.14.2/24   | 10.10.14.0/24

| R14          | e0/1      | 10.10.15.2/24   | 10.10.15.0/24

### Настройки:

# ***1. Настройка IP SLA на маршрутизаторе R9***

**R9**

track 9 ip sla 9 reachability
 delay down 30 up 30

ip route 0.0.0.0 0.0.0.0 10.10.6.1 track 9
ip route 0.0.0.0 0.0.0.0 10.10.7.1 250

ip sla 9
 icmp-echo 10.10.6.1 source-ip 10.10.6.2
 frequency 10
ip sla schedule 9 life forever start-time now
---------------------------------------------
R9#sh ip sla statistics 9                    ------------------— показывает детальную статистику по операции №9 
IPSLAs Latest Operation Statistics

IPSLA operation id: 9
        Latest RTT: 1 milliseconds
Latest operation start time: 15:46:18 UTC Tue Dec 8 2026
Latest operation return code: OK                        ---------------------говорит, что тест успешен, IP SLA работает
Number of successes: 27
Number of failures: 68
Operation time to live: Forever

R9#sh ip sla summary                                                   ----------- — даёт краткий обзор всех операций IP SLA
IPSLAs Latest Operation Summary
Codes: * active, ^ inactive, ~ pending

ID           Type        Destination       Stats       Return      Last
                                           (ms)        Code        Run
-----------------------------------------------------------------------
*9           icmp-echo   10.10.6.1         RTT=1       OK          6 seconds a


# ***2. Настройка OSPF на маршрутизаторах R1, R2, R3.***

**R1**

router ospf 123
 router-id 1.1.1.1
 redistribute bgp 101 metric 100 subnets
 network 1.1.1.1 0.0.0.0 area 0
 network 10.10.1.0 0.0.0.255 area 0
 network 10.10.2.0 0.0.0.255 area 0
----------------------------------------------------------------------------
CA#sh ip ospf neighbor                                                      --------------— таблица соседей. Это главный индикатор "работает ли OSPF", видно что OSPF работает.

Neighbor ID     Pri   State           Dead Time   Address         Interface
3.3.3.3           1   FULL/DR         00:00:37    10.10.2.2       Ethernet0/1
2.2.2.2           1   FULL/DR         00:00:33    10.10.1.2       Ethernet0/0
-----------------------------------------------------------------------------
CA#sh ip route ospf                                                          ---------------— только OSPF‑маршруты в таблице маршрутизации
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

      2.0.0.0/32 is subnetted, 1 subnets
O        2.1.1.1 [110/11] via 10.10.1.2, 00:53:25, Ethernet0/0
      3.0.0.0/32 is subnetted, 1 subnets
O        3.1.1.1 [110/11] via 10.10.2.2, 00:53:35, Ethernet0/1

R2

router ospf 123
 router-id 2.2.2.2
 network 2.1.1.1 0.0.0.0 area 0
 network 10.10.1.0 0.0.0.255 area 0

**R3**

router ospf 123
 router-id 3.3.3.3
 network 3.1.1.1 0.0.0.0 area 0
 network 10.10.2.0 0.0.0.255 area 0

# ***3. Настройка IS-IS между маршрутизаторами R6, R7, R8.***

**R6**

router isis 678
 net 49.0001.0000.0001.00
 is-type level-2-only
 redistribute bgp 501
-------------------------
R6#sh isis neighbors     -----------------------наличие соседей, это главный индикатор что IS-IS работает

Tag 678:
System Id      Type Interface   IP Address      State Holdtime Circuit Id
Router         L2   Et0/2       172.168.1.2     UP    25       00
Router         L2   Et0/1       172.168.2.2     UP    26       00

R6#sh ip route isis                                                      ------------------— только маршруты от IS‑IS в таблице маршрутизации
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2
       i - IS-IS, su - IS-IS summary, L1 - IS-IS level-1, L2 - IS-IS level-2
       ia - IS-IS inter area, * - candidate default, U - per-user static route
       o - ODR, P - periodic downloaded static route, H - NHRP, l - LISP
       a - application route
       + - replicated route, % - next hop override

Gateway of last resort is 10.10.8.1 to network 0.0.0.0

      172.168.0.0/16 is variably subnetted, 5 subnets, 2 masks
i L2     172.168.3.0/24 [115/20] via 172.168.2.2, 01:07:36, Ethernet0/1
                        [115/20] via 172.168.1.2, 01:07:36, Ethernet0/2

**R7**

router isis 678
 net 49.0001.0000.0000.0002.00
 is-type level-2-only

**R8**

router isis 678
 net 49.0001.0000.0000.0003.00
 is-type level-2-only

# ***4. Настройка EIGRP между маршрутизаторами R12, R13, R14.***

**R12**

router eigrp 234
 network 10.10.13.0 0.0.0.255
 network 10.10.14.0 0.0.0.255
 redistribute bgp 601 metric 1000 100 255 1 1500
 eigrp router-id 1.2.0.0
----------------------------------------------------------------------------------
R12#sh ip eigrp neighbors                                                          -------------- таблица соседства, это главный индикатор работает ли EIGRP
EIGRP-IPv4 Neighbors for AS(234)
H   Address                 Interface              Hold Uptime   SRTT   RTO  Q  Seq
                                                   (sec)         (ms)       Cnt Num
1   10.10.13.2              Et0/1                    13 01:19:10  651  3906  0  16
0   10.10.14.2              Et0/2                    14 01:19:10  654  3924  0  16

R12#sh ip route eigrp                                                              ------------— только маршруты от EIGRP в таблице маршрутизации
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

      10.0.0.0/8 is variably subnetted, 18 subnets, 2 masks
D        10.10.15.0/24 [90/307200] via 10.10.14.2, 01:19:41, Ethernet0/2
                       [90/307200] via 10.10.13.2, 01:19:41, Ethernet0/1

**R13**

router eigrp 234
 network 10.10.13.0 0.0.0.255
 network 10.10.15.0 0.0.0.255
 eigrp router-id 1.3.0.0

**R14**

router eigrp 234
 network 10.10.14.0 0.0.0.255
 network 10.10.15.0 0.0.0.255
 eigrp router-id 1.4.0.0

# ***5. Настроить BGP между маршрутизаторами R2, R3, R4, R5, R6, R9, R12.***

**R2**

router bgp 101
 bgp router-id 2.0.0.0
 bgp log-neighbor-changes
 network 10.10.1.0 mask 255.255.255.0
 network 10.10.200.1 mask 255.255.255.255
 redistribute connected
 redistribute ospf 123 match internal external 1 external 2
 neighbor 10.10.1.1 remote-as 101
 neighbor 10.10.4.2 remote-as 201
---------------------------------------------------------------------------
R2#sh ip route bgp                                                         ----------------— показывает BGP соседство, BGP‑маршруты в таблице маршрутизации показывают что BGP работает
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

      10.0.0.0/8 is variably subnetted, 17 subnets, 2 masks
B        10.10.5.0/24 [20/0] via 10.10.4.2, 01:14:50
B        10.10.6.0/24 [20/0] via 10.10.4.2, 01:14:50
B        10.10.7.0/24 [20/0] via 10.10.4.2, 01:14:50
B        10.10.8.0/24 [20/0] via 10.10.4.2, 01:14:50
B        10.10.9.0/24 [20/0] via 10.10.4.2, 01:14:50
B        10.10.10.0/24 [20/0] via 10.10.4.2, 01:14:50
B        10.10.11.0/24 [20/0] via 10.10.4.2, 01:14:50
B        10.10.13.0/24 [20/0] via 10.10.4.2, 01:14:50
B        10.10.14.0/24 [20/0] via 10.10.4.2, 01:14:50
B        10.10.15.0/24 [20/0] via 10.10.4.2, 01:14:50
      172.168.0.0/24 is subnetted, 3 subnets
B        172.168.1.0 [20/0] via 10.10.4.2, 01:14:50
B        172.168.2.0 [20/0] via 10.10.4.2, 01:14:50
B        172.168.3.0 [20/0] via 10.10.4.2, 01:14:50

**R3**

Router#sh run | s bgp
router bgp 101
 bgp router-id 3.0.0.0
 bgp log-neighbor-changes
 network 10.10.2.0 mask 255.255.255.0
 redistribute connected
 redistribute ospf 123 match internal external 1 external 2
 neighbor 10.10.2.1 remote-as 101
 neighbor 10.10.5.2 remote-as 401

**R4**

Router#sh run | s bgp
router bgp 201
 bgp router-id 4.0.0.0
 bgp log-neighbor-changes
 redistribute connected
 neighbor 10.10.4.1 remote-as 101
 neighbor 10.10.6.2 remote-as 301
 neighbor 10.10.6.2 next-hop-self
 neighbor 10.10.8.2 remote-as 501
 neighbor 10.10.8.2 next-hop-self

**R5**

Router#sh run | s bgp
router bgp 401
 bgp router-id 5.0.0.0
 bgp log-neighbor-changes
 redistribute connected
 neighbor 10.10.5.1 remote-as 101
 neighbor 10.10.7.2 remote-as 301
 neighbor 10.10.9.2 remote-as 601
 neighbor 10.10.9.2 next-hop-self

**R6**

R6#sh run | s bgp
 redistribute bgp 501
router bgp 501
 bgp router-id 6.0.0.0
 bgp log-neighbor-changes
 network 10.10.200.2 mask 255.255.255.255
 redistribute connected
 redistribute isis 678 level-2 metric 100
 neighbor 10.10.8.1 remote-as 201

**R9**

R9#sh run | s bgp
router bgp 301
 bgp router-id 9.0.0.0
 bgp log-neighbor-changes
 network 10.10.200.3 mask 255.255.255.255
 redistribute connected
 neighbor 10.10.6.1 remote-as 201
 neighbor 10.10.7.1 remote-as 401
 neighbor 10.10.7.1 next-hop-self
 neighbor 10.10.10.2 remote-as 301
 neighbor 10.10.10.2 route-reflector-client
 neighbor 10.10.10.2 next-hop-self
 neighbor 10.10.11.2 remote-as 301
 neighbor 10.10.11.2 route-reflector-client
 neighbor 10.10.11.2 next-hop-self

**R12**

R12#sh run | s bgp
 redistribute bgp 601 metric 1000 100 255 1 1500
router bgp 601
 bgp router-id 1.2.0.0
 bgp log-neighbor-changes
 redistribute connected
 redistribute eigrp 234
 neighbor 10.10.9.1 remote-as 401

# ***6. Настроить NAT на маршрутизаторе R6.***

**R6**

interface Ethernet0/0
 ip address 10.10.8.2 255.255.255.0
 ip nat outside
 ip virtual-reassembly in
!
interface Ethernet0/1
 ip address 172.168.2.1 255.255.255.0
 ip router isis 678
 ip nat inside
 ip virtual-reassembly in
 isis network point-to-point
!
interface Ethernet0/2
 ip address 172.168.1.1 255.255.255.0
 ip router isis 678
 ip nat inside
 ip virtual-reassembly in
 isis network point-to-point

ip nat pool isov 10.10.8.2 10.10.8.2 netmask 255.255.255.0
ip nat inside source list 6 pool isov overload
ip route 0.0.0.0 0.0.0.0 10.10.8.1

access-list 6 permit 172.168.1.0 0.0.0.255
access-list 6 permit 172.168.2.0 0.0.0.255
access-list 6 permit 172.168.3.0 0.0.0.255
----------------------------------------------------------
R6#sh ip nat translations                                                  -------------— показывает текущие активные записи трансляции, это показывает что nat работает
Pro Inside global      Inside local       Outside local      Outside global
icmp 10.10.8.2:1       172.168.1.2:1      10.10.4.1:1        10.10.4.1:1

R6#sh ip nat statistics                                                    ------------— сводная статистика nat
Total active translations: 0 (0 static, 0 dynamic; 0 extended)
Peak translations: 1, occurred 00:13:23 ago
Outside interfaces:
  Ethernet0/0
Inside interfaces:
  Ethernet0/1, Ethernet0/2
Hits: 10  Misses: 0
CEF Translated packets: 10, CEF Punted packets: 0
Expired translations: 1
Dynamic mappings:
-- Inside Source
[Id: 1] access-list 6 pool isov refcount 0
 pool isov: netmask 255.255.255.0
        start 10.10.8.2 end 10.10.8.2
        type generic, total addresses 1, allocated 0 (0%), misses 0

Total doors: 0
Appl doors: 0
Normal doors: 0
Queued Packets: 0

***7. Настроить сервер NTP на маршрутизаторе R1.***

**R1**

ntp master 2
ntp update-calendar

interface Ethernet0/0
 ip address 10.10.1.1 255.255.255.0
 ntp broadcast
 mpls ip
!
interface Ethernet0/1
 ip address 10.10.2.1 255.255.255.0
 ntp broadcast
 mpls ip
------------------------------------
CA#sh ntp status                                                             --------------показывает когда устройство сенхронизировалось
Clock is synchronized, stratum 2, reference is 127.127.1.1
nominal freq is 250.0000 Hz, actual freq is 250.0000 Hz, precision is 2**10
ntp uptime is 8555500 (1/100 of seconds), resolution is 4000
reference time is EEC3EF4A.7CED92C0 (15:16:26.488 UTC Wed Dec 9 2026)
clock offset is 0.0000 msec, root delay is 0.00 msec
root dispersion is 2.21 msec, peer dispersion is 1.20 msec
loopfilter state is 'CTRL' (Normal Controlled Loop), drift is 0.000000000 s/s
system poll interval is 16, last update was 2 sec ago.

CA#sh ntp associations                                                        ------------— список NTP‑источников и их статус, показывает что R1 сам является ntp сервером 

  address         ref clock       st   when   poll reach  delay  offset   disp
*~127.127.1.1     .LOCL.           1      6     16   377  0.000   0.000  1.204
 * sys.peer, # selected, + candidate, - outlyer, x falseticker, ~ configured

R2#sh ntp associations

  address         ref clock       st   when   poll reach  delay  offset   disp
*~10.10.1.1       127.127.1.1      2    910   1024   377  0.000   0.000  2.006
 * sys.peer, # selected, + candidate, - outlyer, x falseticker, ~ configured

R6#sh ntp associations

  address         ref clock       st   when   poll reach  delay  offset   disp
*~10.10.1.1       127.127.1.1      2    803   1024   377  1.000   0.500  1.990
 * sys.peer, # selected, + candidate, - outlyer, x falseticker, ~ configured

R9#sh ntp associations

  address         ref clock       st   when   poll reach  delay  offset   disp
*~10.10.1.1       127.127.1.1      2    672   1024   377  1.000  -0.500  2.071
 * sys.peer, # selected, + candidate, - outlyer, x falseticker, ~ configured

# ***8. Настроить MPLS между маршрутизаторами R1, R2, R3.***

**R1**

mpls label protocol ldp

mpls ldp router-id Loopback0

interface Ethernet0/0
 ip address 10.10.1.1 255.255.255.0
 ntp broadcast
 mpls ip
!
interface Ethernet0/1
 ip address 10.10.2.1 255.255.255.0
 ntp broadcast
 mpls ip
-----------------------------------
CA#sh mpls forwarding-table                                             ------------------ таблица меток: какие префиксы получили локальную метку, какие входящие метки маршрутизатор знает
Local      Outgoing   Prefix           Bytes Label   Outgoing   Next Hop
Label      Label      or Tunnel Id     Switched      interface
16         Pop Label  3.1.1.1/32       0             Et0/1      10.10.2.2
17         Pop Label  2.1.1.1/32       0             Et0/0      10.10.1.2

CA#sh mpls ldp neighbor                                                  ----------------- главный индикатор: есть ли LDP-соседство, есть, mpls настроен.
    Peer LDP Ident: 3.1.1.1:0; Local LDP Ident 1.1.1.1:0
        TCP connection: 3.1.1.1.48124 - 1.1.1.1.646
        State: Oper; Msgs sent/rcvd: 1650/1652; Downstream
        Up time: 23:56:51
        LDP discovery sources:
          Ethernet0/1, Src IP addr: 10.10.2.2
        Addresses bound to peer LDP Ident:
          10.10.2.2       3.1.1.1         10.10.5.1
    Peer LDP Ident: 2.1.1.1:0; Local LDP Ident 1.1.1.1:0
        TCP connection: 2.1.1.1.16493 - 1.1.1.1.646
        State: Oper; Msgs sent/rcvd: 1652/1652; Downstream
        Up time: 23:56:31
        LDP discovery sources:
          Ethernet0/0, Src IP addr: 10.10.1.2
        Addresses bound to peer LDP Ident:
          10.10.1.2       2.1.1.1         10.10.4.1       10.10.200.1

**R2**

mpls label protocol ldp

mpls ldp router-id Loopback0

interface Ethernet0/0
 ip address 10.10.1.2 255.255.255.0
 mpls ip
-----------------------------------
R2#sh mpls ldp neighbor                                  ----------------- главный индикатор: есть ли LDP-соседство, есть, mpls настроен.
    Peer LDP Ident: 1.1.1.1:0; Local LDP Ident 2.1.1.1:0
        TCP connection: 1.1.1.1.646 - 2.1.1.1.16493
        State: Oper; Msgs sent/rcvd: 1662/1662; Downstream
        Up time: 1d00h
        LDP discovery sources:
          Ethernet0/0, Src IP addr: 10.10.1.1
        Addresses bound to peer LDP Ident:
          10.10.1.1       1.1.1.1         10.10.2.1

R2#sh mpls forwarding-table
Local      Outgoing   Prefix           Bytes Label   Outgoing   Next Hop
Label      Label      or Tunnel Id     Switched      interface
16         16         3.1.1.1/32       0             Et0/0      10.10.1.1
17         Pop Label  1.1.1.1/32       0             Et0/0      10.10.1.1
18         Pop Label  10.10.2.0/24     0             Et0/0      10.10.1.1

**R3**

mpls label protocol ldp

mpls ldp router-id Loopback0

interface Ethernet0/0
 ip address 10.10.2.2 255.255.255.0
 mpls ip
----------------------------
Router#sh mpls forwarding-table
Local      Outgoing   Prefix           Bytes Label   Outgoing   Next Hop
Label      Label      or Tunnel Id     Switched      interface
16         Pop Label  1.1.1.1/32       0             Et0/0      10.10.2.1
17         Pop Label  10.10.1.0/24     0             Et0/0      10.10.2.1
18         17         2.1.1.1/32       0             Et0/0      10.10.2.1

Router#sh mpls ldp neighbor                                              ----------------- главный индикатор: есть ли LDP-соседство, есть, mpls настроен.
    Peer LDP Ident: 1.1.1.1:0; Local LDP Ident 3.1.1.1:0
        TCP connection: 1.1.1.1.646 - 3.1.1.1.48124
        State: Oper; Msgs sent/rcvd: 1666/1664; Downstream
        Up time: 1d00h
        LDP discovery sources:
          Ethernet0/0, Src IP addr: 10.10.2.1
        Addresses bound to peer LDP Ident:
          10.10.1.1       1.1.1.1         10.10.2.1

# ***9. Настроить центр сертификации (CA) на маршрутизаторе R1. Настроить IPSEC over DMVPN на маршрутизаторах R2, R6, R9, R12 с использование сертификатов полученных у CA.***

**R1**
центр сертификации (CA)

ip domain name privet.ru
ip host ca.privet.ru 10.10.1.1

crypto pki server ca
 database level complete
 no database archive
 grant auto
 hash sha256
!
crypto pki trustpoint ca
 revocation-check crl
 rsakeypair ca

ip http server
ip dns server
------------------------------
CA#sh crypto pki server                                                  --------------— сводка по локальному CA, показывает что CA настроен.
Certificate Server ca:
    Status: enabled
    State: enabled
    Server's configuration is locked  (enter "shut" to unlock it)
    Issuer name: CN=ca
    CA cert fingerprint: 801BD93C BC62A24B 98069D30 7E8D35C8
    Granting mode is: auto
    Last certificate issued serial number (hex): 5
    CA certificate expiration timer: 16:05:25 UTC Nov 23 2029
    CRL NextUpdate timer: 20:26:37 UTC Dec 9 2026
    Current primary storage dir: nvram:
    Database Level: Complete - all issued certs written as <serialnum>.cer

CA#sh crypto pki certificates verbose                                     -----------------подробно о сертификатах
CA Certificate
  Status: Available
  Version: 3
  Certificate Serial Number (hex): 01
  Certificate Usage: Signature
  Issuer:
    cn=ca
  Subject:
    cn=ca
  Validity Date:
    start date: 16:05:25 UTC Nov 24 2026
    end   date: 16:05:25 UTC Nov 23 2029
  Subject Key Info:
    Public Key Algorithm: rsaEncryption
    RSA Public Key: (1024 bit)
  Signature Algorithm: SHA256 with RSA Encryption
  Fingerprint MD5: 801BD93C BC62A24B 98069D30 7E8D35C8
  Fingerprint SHA1: AB83EDF0 5CC037D8 E745C5BA 30DA73C5 B976DA6D
  X509v3 extensions:
    X509v3 Key Usage: 86000000
      Digital Signature
      Key Cert Sign
      CRL Signature
    X509v3 Subject Key ID: BC0A1DB7 9F316D11 F2B63F03 11A0C491 5F25DA52
    X509v3 Basic Constraints:
        CA: TRUE
    X509v3 Authority Key ID: BC0A1DB7 9F316D11 F2B63F03 11A0C491 5F25DA52
    Authority Info Access:
  Associated Trustpoints: ca
  Storage: nvram:ca#1CA.cer

**R2**

ip domain name privet.ru
ip name-server 10.10.1.1

crypto pki trustpoint ca
 enrollment url http://ca:80
 serial-number
 ip-address 10.10.4.1
 revocation-check none

crypto isakmp policy 10
 encr aes 256
 group 14

crypto ipsec transform-set tun26912 esp-aes 256 esp-sha-hmac
 mode transport

crypto ipsec profile Tun26912
 set transform-set tun26912

interface Tunnel26912
 ip address 10.10.200.1 255.255.255.0
 no ip redirects
 ip mtu 1400
 ip nhrp map multicast dynamic
 ip nhrp network-id 200
 ip nhrp redirect
 ip tcp adjust-mss 1360
 tunnel source Ethernet0/2
 tunnel mode gre multipoint
 tunnel protection ipsec profile Tun26912

router bgp 101
 bgp router-id 2.0.0.0
 bgp log-neighbor-changes
 network 10.10.1.0 mask 255.255.255.0
 network 10.10.200.1 mask 255.255.255.255
 redistribute connected
 redistribute ospf 123 match internal external 1 external 2
 neighbor 10.10.1.1 remote-as 101
 neighbor 10.10.4.2 remote-as 201
-----------------------------------------------------------
R2#sh crypto pki certificates                              ------------------------показывает что R2 получил сертификат у R1(CA)
Certificate
  Status: Available
  Certificate Serial Number (hex): 03
  Certificate Usage: General Purpose
  Issuer:
    cn=ca
  Subject:
    Name: R2.privet.ru
    IP Address: 10.10.4.1
    Serial Number: 67108896
    serialNumber=67108896+ipaddress=10.10.4.1+hostname=R2.privet.ru
  Validity Date:
    start date: 16:45:12 UTC Nov 24 2026
    end   date: 16:45:12 UTC Nov 24 2027
  Associated Trustpoints: ca
  Storage: nvram:ca#3.cer

CA Certificate
  Status: Available
  Certificate Serial Number (hex): 01
  Certificate Usage: Signature
  Issuer:
    cn=ca
  Subject:
    cn=ca
  Validity Date:
    start date: 16:05:25 UTC Nov 24 2026
    end   date: 16:05:25 UTC Nov 23 2029
  Associated Trustpoints: ca
  Storage: nvram:ca#1CA.cer
-----------------------------------------------------------
R2#ping 10.10.200.2 source 10.10.200.1                             --------------- туннели Tunnel26912  доступны
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 10.10.200.2, timeout is 2 seconds:
Packet sent with a source address of 10.10.200.1
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/5/6 ms
R2#ping 10.10.200.3 source 10.10.200.1
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 10.10.200.3, timeout is 2 seconds:
Packet sent with a source address of 10.10.200.1
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/7/15 ms
R2#ping 10.10.200.4 source 10.10.200.1
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 10.10.200.4, timeout is 2 seconds:
Packet sent with a source address of 10.10.200.1
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 6/6/7 ms
---------------------------------------------------------------------
R2#sh int tun26912                                                   -------------- показывает состояние туннеля, туннель поднят и работает.
Tunnel26912 is up, line protocol is up
  Hardware is Tunnel
  Internet address is 10.10.200.1/24
  MTU 17916 bytes, BW 100 Kbit/sec, DLY 50000 usec,
     reliability 255/255, txload 1/255, rxload 1/255
  Encapsulation TUNNEL, loopback not set
  Keepalive not set
  Tunnel linestate evaluation up
  Tunnel source 10.10.4.1 (Ethernet0/2)
   Tunnel Subblocks:
      src-track:
         Tunnel26912 source tracking subblock associated with Ethernet0/2
          Set of tunnels with source Ethernet0/2, 1 member (includes iterators), on interface <OK>
  Tunnel protocol/transport multi-GRE/IP
    Key disabled, sequencing disabled
    Checksumming of packets disabled
  Tunnel TTL 255, Fast tunneling enabled
  Tunnel transport MTU 1476 bytes
  Tunnel transmit bandwidth 8000 (kbps)
  Tunnel receive bandwidth 8000 (kbps)
  Tunnel protection via IPSec (profile "Tun26912")                                               ---------------показывает что туннель защищен и его профиль защиты
  Last input 00:03:03, output never, output hang never
  Last clearing of "show interface" counters 1d00h
  Input queue: 0/75/0/0 (size/max/drops/flushes); Total output drops: 0
  Queueing strategy: fifo
  Output queue: 0/0 (size/max)
  5 minute input rate 0 bits/sec, 0 packets/sec
  5 minute output rate 0 bits/sec, 0 packets/sec
     134 packets input, 15704 bytes, 0 no buffer                        -----------------------входящий трафик
     Received 0 broadcasts (0 IP multicasts)
     0 runts, 0 giants, 0 throttles
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored, 0 abort
     134 packets output, 17984 bytes, 0 underruns                       -----------------------исходящий трафик
     0 output errors, 0 collisions, 0 interface resets
     0 unknown protocol drops
     0 output buffer failures, 0 output buffers swapped out

**R6**

ip domain name privet.ru
ip name-server 10.10.1.1

crypto pki trustpoint ca
 enrollment url http://ca:80
 serial-number
 ip-address 10.10.8.2
 revocation-check none

crypto isakmp policy 10
 encr aes 256
 group 14

crypto ipsec transform-set tun26912 esp-aes 256 esp-sha-hmac
 mode transport

crypto ipsec profile Tun26912
 set transform-set tun26912

interface Tunnel26912
 ip address 10.10.200.2 255.255.255.0
 no ip redirects
 ip mtu 1400
 ip nhrp map 10.10.200.1 10.10.4.1
 ip nhrp network-id 200
 ip nhrp nhs 10.10.200.1
 ip nhrp shortcut
 ip tcp adjust-mss 1360
 tunnel source Ethernet0/0
 tunnel mode gre multipoint
 tunnel protection ipsec profile Tun26912

router bgp 501
 bgp router-id 6.0.0.0
 bgp log-neighbor-changes
 network 10.10.200.2 mask 255.255.255.255
 redistribute connected
 redistribute isis 678 level-2 metric 100
 neighbor 10.10.8.1 remote-as 201
-----------------------------------------
R6#sh crypto pki certificates                                     ------------------------показывает что R6 получил сертификат у R1(CA)
Certificate
  Status: Available
  Certificate Serial Number (hex): 04
  Certificate Usage: General Purpose
  Issuer:
    cn=ca
  Subject:
    Name: R6.privet.ru
    IP Address: 10.10.8.2
    Serial Number: 67108960
    serialNumber=67108960+ipaddress=10.10.8.2+hostname=R6.privet.ru
  Validity Date:
    start date: 16:46:37 UTC Nov 24 2026
    end   date: 16:46:37 UTC Nov 24 2027
  Associated Trustpoints: ca
  Storage: nvram:ca#4.cer

CA Certificate
  Status: Available
  Certificate Serial Number (hex): 01
  Certificate Usage: Signature
  Issuer:
    cn=ca
  Subject:
    cn=ca
  Validity Date:
    start date: 16:05:25 UTC Nov 24 2026
    end   date: 16:05:25 UTC Nov 23 2029
  Associated Trustpoints: ca
  Storage: nvram:ca#1CA.cer
-------------------------------------------
R6#sh int tun26912                         -------------- показывает состояние туннеля , туннель поднят и работает.
Tunnel26912 is up, line protocol is up
  Hardware is Tunnel
  Internet address is 10.10.200.2/24
  MTU 17916 bytes, BW 100 Kbit/sec, DLY 50000 usec,
     reliability 255/255, txload 1/255, rxload 1/255
  Encapsulation TUNNEL, loopback not set
  Keepalive not set
  Tunnel linestate evaluation up
  Tunnel source 10.10.8.2 (Ethernet0/0)
   Tunnel Subblocks:
      src-track:
         Tunnel26912 source tracking subblock associated with Ethernet0/0
          Set of tunnels with source Ethernet0/0, 1 member (includes iterators), on interface <OK>
  Tunnel protocol/transport multi-GRE/IP
    Key disabled, sequencing disabled
    Checksumming of packets disabled
  Tunnel TTL 255, Fast tunneling enabled
  Tunnel transport MTU 1476 bytes
  Tunnel transmit bandwidth 8000 (kbps)
  Tunnel receive bandwidth 8000 (kbps)
  Tunnel protection via IPSec (profile "Tun26912")
  Last input 00:14:42, output never, output hang never
  Last clearing of "show interface" counters 1d01h
  Input queue: 0/75/0/0 (size/max/drops/flushes); Total output drops: 7
  Queueing strategy: fifo
  Output queue: 0/0 (size/max)
  5 minute input rate 0 bits/sec, 0 packets/sec
  5 minute output rate 0 bits/sec, 0 packets/sec
     48 packets input, 6408 bytes, 0 no buffer
     Received 0 broadcasts (0 IP multicasts)
     0 runts, 0 giants, 0 throttles
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored, 0 abort
     55 packets output, 6460 bytes, 0 underruns
     0 output errors, 0 collisions, 0 interface resets
     0 unknown protocol drops
     0 output buffer failures, 0 output buffers swapped out

**R9**

ip domain name privet.ru
ip name-server 10.10.1.1

crypto pki trustpoint ca
 enrollment url http://ca:80
 serial-number
 ip-address 10.10.6.2
 revocation-check none

crypto isakmp policy 10
 encr aes 256
 group 14

crypto ipsec transform-set tun26912 esp-aes 256 esp-sha-hmac
 mode transport

crypto ipsec profile Tun26912
 set transform-set tun26912

interface Tunnel26912
 ip address 10.10.200.3 255.255.255.0
 no ip redirects
 ip mtu 1400
 ip nhrp map 10.10.200.1 10.10.4.1
 ip nhrp map multicast 10.10.4.1
 ip nhrp network-id 200
 ip nhrp nhs 10.10.200.1
 ip nhrp shortcut
 ip tcp adjust-mss 1360
 tunnel source Ethernet0/0
 tunnel mode gre multipoint
 tunnel protection ipsec profile Tun26912

router bgp 301
 bgp router-id 9.0.0.0
 bgp log-neighbor-changes
 network 10.10.200.3 mask 255.255.255.255
 redistribute connected
 neighbor 10.10.6.1 remote-as 201
 neighbor 10.10.7.1 remote-as 401
 neighbor 10.10.7.1 next-hop-self
 neighbor 10.10.10.2 remote-as 301
 neighbor 10.10.10.2 route-reflector-client
 neighbor 10.10.10.2 next-hop-self
 neighbor 10.10.11.2 remote-as 301
 neighbor 10.10.11.2 route-reflector-client
 neighbor 10.10.11.2 next-hop-self
--------------------------------------------
R9#sh crypto pki certificates                                    ---------------------------------------показывает что R9 получил сертификат у R1(CA)
Certificate
  Status: Available
  Certificate Serial Number (hex): 05
  Certificate Usage: General Purpose
  Issuer:
    cn=ca
  Subject:
    Name: R9.privet.ru
    IP Address: 10.10.6.2
    Serial Number: 67109008
    serialNumber=67109008+ipaddress=10.10.6.2+hostname=R9.privet.ru
  Validity Date:
    start date: 16:47:26 UTC Nov 24 2026
    end   date: 16:47:26 UTC Nov 24 2027
  Associated Trustpoints: ca
  Storage: nvram:ca#5.cer

CA Certificate
  Status: Available
  Certificate Serial Number (hex): 01
  Certificate Usage: Signature
  Issuer:
    cn=ca
  Subject:
    cn=ca
  Validity Date:
    start date: 16:05:25 UTC Nov 24 2026
    end   date: 16:05:25 UTC Nov 23 2029
  Associated Trustpoints: ca
  Storage: nvram:ca#1CA.cer
-------------------------------------------------------------------
R9#sh int tun 26912                                                ---------------------------------------------- показывает состояние туннеля , туннель поднят и работает.
Tunnel26912 is up, line protocol is up
  Hardware is Tunnel
  Internet address is 10.10.200.3/24
  MTU 17916 bytes, BW 100 Kbit/sec, DLY 50000 usec,
     reliability 255/255, txload 1/255, rxload 1/255
  Encapsulation TUNNEL, loopback not set
  Keepalive not set
  Tunnel linestate evaluation up
  Tunnel source 10.10.6.2 (Ethernet0/0)
   Tunnel Subblocks:
      src-track:
         Tunnel26912 source tracking subblock associated with Ethernet0/0
          Set of tunnels with source Ethernet0/0, 1 member (includes iterators), on interface <OK>
  Tunnel protocol/transport multi-GRE/IP
    Key disabled, sequencing disabled
    Checksumming of packets disabled
  Tunnel TTL 255, Fast tunneling enabled
  Tunnel transport MTU 1476 bytes
  Tunnel transmit bandwidth 8000 (kbps)
  Tunnel receive bandwidth 8000 (kbps)
  Tunnel protection via IPSec (profile "Tun26912")
  Last input 00:19:54, output never, output hang never
  Last clearing of "show interface" counters 1d01h
  Input queue: 0/75/0/0 (size/max/drops/flushes); Total output drops: 7
  Queueing strategy: fifo
  Output queue: 0/0 (size/max)
  5 minute input rate 0 bits/sec, 0 packets/sec
  5 minute output rate 0 bits/sec, 0 packets/sec
     43 packets input, 5788 bytes, 0 no buffer
     Received 0 broadcasts (0 IP multicasts)
     0 runts, 0 giants, 0 throttles
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored, 0 abort
     50 packets output, 5840 bytes, 0 underruns
     0 output errors, 0 collisions, 0 interface resets
     0 unknown protocol drops
     0 output buffer failures, 0 output buffers swapped out

**R12**

ip domain name privet.ru
ip name-server 10.10.1.1

crypto pki trustpoint ca
 enrollment url http://ca:80
 serial-number
 ip-address 10.10.9.2
 revocation-check none

crypto isakmp policy 10
 encr aes 256
 group 14

crypto ipsec transform-set tun26912 esp-aes 256 esp-sha-hmac
 mode transport

crypto ipsec profile Tun26912
 set transform-set tun26912

interface Tunnel26912
 ip address 10.10.200.4 255.255.255.0
 no ip redirects
 ip mtu 1400
 ip nhrp map 10.10.200.1 10.10.4.1
 ip nhrp map multicast 10.10.4.1
 ip nhrp network-id 200
 ip nhrp nhs 10.10.200.1
 ip nhrp shortcut
 ip tcp adjust-mss 1360
 tunnel source Ethernet0/0
 tunnel mode gre multipoint
 tunnel protection ipsec profile Tun26912

router bgp 601
 bgp router-id 1.2.0.0
 bgp log-neighbor-changes
 network 10.10.200.4 mask 255.255.255.255
 redistribute connected
 redistribute eigrp 234
 neighbor 10.10.9.1 remote-as 401
----------------------------------------------------------------
R12#sh crypto pki certificates                                  ---------------------показывает что R9 получил сертификат у R1(CA)                              
Certificate
  Status: Available
  Certificate Serial Number (hex): 02
  Certificate Usage: General Purpose
  Issuer:
    cn=ca
  Subject:
    Name: R12.privet.ru
    IP Address: 10.10.9.2
    Serial Number: 67109056
    serialNumber=67109056+ipaddress=10.10.9.2+hostname=R12.privet.ru
  Validity Date:
    start date: 16:44:08 UTC Nov 24 2026
    end   date: 16:44:08 UTC Nov 24 2027
  Associated Trustpoints: ca
  Storage: nvram:ca#2.cer

CA Certificate
  Status: Available
  Certificate Serial Number (hex): 01
  Certificate Usage: Signature
  Issuer:
    cn=ca
  Subject:
    cn=ca
  Validity Date:
    start date: 16:05:25 UTC Nov 24 2026
    end   date: 16:05:25 UTC Nov 23 2029
  Associated Trustpoints: ca
  Storage: nvram:ca#1CA.cer
------------------------------------------
R12#sh int tun26912                       ---------------------------------------------- показывает состояние туннеля, туннель поднят и работает.
Tunnel26912 is up, line protocol is up
  Hardware is Tunnel
  Internet address is 10.10.200.4/24
  MTU 17916 bytes, BW 100 Kbit/sec, DLY 50000 usec,
     reliability 255/255, txload 1/255, rxload 1/255
  Encapsulation TUNNEL, loopback not set
  Keepalive not set
  Tunnel linestate evaluation up
  Tunnel source 10.10.9.2 (Ethernet0/0)
   Tunnel Subblocks:
      src-track:
         Tunnel26912 source tracking subblock associated with Ethernet0/0
          Set of tunnels with source Ethernet0/0, 1 member (includes iterators), on interface <OK>
  Tunnel protocol/transport multi-GRE/IP
    Key disabled, sequencing disabled
    Checksumming of packets disabled
  Tunnel TTL 255, Fast tunneling enabled
  Tunnel transport MTU 1476 bytes
  Tunnel transmit bandwidth 8000 (kbps)
  Tunnel receive bandwidth 8000 (kbps)
  Tunnel protection via IPSec (profile "Tun26912")
  Last input 00:00:58, output never, output hang never
  Last clearing of "show interface" counters 1d01h
  Input queue: 0/75/0/0 (size/max/drops/flushes); Total output drops: 7
  Queueing strategy: fifo
  Output queue: 0/0 (size/max)
  5 minute input rate 0 bits/sec, 0 packets/sec
  5 minute output rate 0 bits/sec, 0 packets/sec
     44 packets input, 5924 bytes, 0 no buffer
     Received 0 broadcasts (0 IP multicasts)
     0 runts, 0 giants, 0 throttles
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored, 0 abort
     51 packets output, 5956 bytes, 0 underruns
     0 output errors, 0 collisions, 0 interface resets
     0 unknown protocol drops
     0 output buffer failures, 0 output buffers swapped out

### Итог выполнения задач:
1. На маршрутизаторе R9 настроил IP SLA c маршрутизаторами R4 и R5.
2. Настроил OSPF между маршрутизаторами R1, R2, R3.
3. Настроил IS-IS между маршрутизаторами R6, R7, R8.
4. Настроил EIGRP между маршрутизаторами R12, R13, R14.
5. Настроил BGP между маршрутизаторами R2, R3, R4, R5, R6, R9, R12.
6. Настроил NAT на маршрутизаторе R6.
7. Настроил сервер NTP на маршрутизаторе R1.
8. Настроил MPLS между маршрутизаторами R1, R2, R3.
9. Настроил центр сертификации (CA) на маршрутизаторе R1. Настроил IPSEC over DMVPN на маршрутизаторах R2, R6, R9, R12 с использование сертификатов полученных у CA.


Все поставленные задачи по проекту на тему "Построение сети распределённой компании: головной офис + филиалы" выполнены успешно.





