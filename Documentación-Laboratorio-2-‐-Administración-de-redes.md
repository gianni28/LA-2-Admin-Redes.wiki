# Síntesis de la metodología seguida para el montaje, configuración y verificación del funcionamiento de la topología en Cisco Packet Tracer:

# 1. Desarrollo del esquema de direccionamiento IPv6 e IPv4:
## Subneteo de la intranet BOG:
![](https://i.ibb.co/S6gwGzV/intranet-bog.png)

## Subneteo de la intranet MAD:
![](https://i.ibb.co/WFVgbwR/intranet-mad.png)

## Subneteo DMZ e ISP BOG:
![](https://i.ibb.co/r58LTz8/Captura-de-pantalla-2024-04-05-181944.png)

## Subneteo ISP ESP
![](https://i.ibb.co/0hsZGv9/ISP-ESP.png)

# 2. Montaje de la topología de red en Cisco Packet Tracer:
![](https://i.ibb.co/Ct1XK8H/topologia.png)
## Configuración de los routers:
ipv6 unicast-routing
int fa0/0
no shut
ipv6 nd managed-config-flag
end
config t
int fa0/0.10
encapsulation dot1q 10
ipv6 address FE80::1 link-local
ipv6 address 2001:1200:A1::1/64
exit
int fa0/0.20
encapsulation dot1q 20
ipv6 address FE80::2 link-local
ipv6 address 2001:1200:A1:1::1/64
exit
int fa0/0.30
encapsulation dot1q 30
ipv6 address FE80::3 link-local
ipv6 address 2001:1200:A1:2::1/64
exit
int fa0/0.40
encapsulation dot1q 40
ipv6 address FE80::4 link-local
ipv6 address 2001:1200:A1:3::1/64
exit
do wr
do show start
