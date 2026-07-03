# DMVPN-Fase-3-Hub-y-Spoke-con-IKEv2

<img width="654" height="276" alt="image" src="https://github.com/user-attachments/assets/edfcc30b-66cc-4465-95dc-13ea7e5fda80" />

**LABORATORIO DE NETWORKING**

**DMVPN Fase 3 Hub y Spoke con IKEv2**

_Documentación Técnica Profesional_

**Heldry Terrero**

Matrícula: 2025-0719

Materia: Seguridad de Redes

Fecha: Junio 2026

|   |
|---|
|⚠ AVISO IMPORTANTE — Este proyecto fue desarrollado únicamente con fines educativos y de laboratorio controlado, en el marco de la asignatura Seguridad de Redes del ITLA. Los scripts y técnicas documentadas SOLO deben ejecutarse en simuladores autorizados (PNetLab, GNS3, EVE-NG). QUEDA ESTRICTAMENTE PROHIBIDO usar este material en redes públicas o de terceros sin autorización explícita. El uso indebido puede constituir un delito conforme a las leyes de ciberseguridad de la República Dominicana.|

  

  

# 1. Objetivo

DMVPN Fase 3 con IKEv2. Diferencias vs Fase 2: ip nhrp redirect en Hub e ip nhrp shortcut en Spokes. IKEv2 con Keyring wildcard. No requiere deshabilitar next-hop-self.

•        Configurar IKEv2 con Keyring wildcard address 0.0.0.0 0.0.0.0.

•        ip nhrp redirect en Hub — envía Redirect al Spoke origen.

•        ip nhrp shortcut en Spokes — instala ruta directa al recibir Redirect.

•        Verificar READY con show crypto ikev2 sa.

# 2. Fase 2 vs Fase 3

|**Característica**|**Fase 2 IKEv1**|**Fase 3 IKEv2**|
|---|---|---|
|Mecanismo S2S|NHRP Resolution|NHRP Redirect + Shortcut|
|Cmd Hub|no next-hop-self eigrp|ip nhrp redirect|
|Cmd Spoke|(ninguno)|ip nhrp shortcut|
|next-hop-self Hub|Debe deshabilitarse|Puede mantenerse activo|
|IKE|IKEv1|IKEv2|
|Estado F1|QM_IDLE|READY|

# 3. Topología

<img width="959" height="557" alt="7-8" src="https://github.com/user-attachments/assets/0dfa15be-f25c-4bd2-909b-92099d474ebf" />

|---|
||

|**Dispositivo**|**Interfaz**|**IP**|**Máscara**|**Descripción**|
|---|---|---|---|---|
|R-ISP|e0/1|20.25.3.1|255.255.255.252|Link Hub|
|R-ISP|e0/0|20.25.4.1|255.255.255.252|Link Spoke1|
|R-ISP|e0/2|20.25.5.1|255.255.255.252|Link Spoke2|
|R-HUB|e0/0|20.25.3.2|255.255.255.252|WAN Hub|
|R-HUB|e0/1|20.25.11.1|255.255.255.0|LAN Hub|
|R-HUB|Tunnel0|20.25.10.1|255.255.255.0|mGRE Hub + nhrp redirect|
|R-SPOKE1|e0/0|20.25.4.2|255.255.255.252|WAN Spoke1|
|R-SPOKE1|e0/1|20.25.12.1|255.255.255.0|LAN Spoke1|
|R-SPOKE1|Tunnel0|20.25.10.2|255.255.255.0|mGRE Spoke1 + nhrp shortcut|
|R-SPOKE2|e0/0|20.25.5.2|255.255.255.252|WAN Spoke2|
|R-SPOKE2|e0/1|20.25.13.1|255.255.255.0|LAN Spoke2|
|R-SPOKE2|Tunnel0|20.25.10.3|255.255.255.0|mGRE Spoke2 + nhrp shortcut|
|PC-HUB|eth0|20.25.11.2|255.255.255.0|Host Hub|
|PC-SPOKE1|eth0|20.25.12.2|255.255.255.0|Host Spoke1|
|PC-SPOKE2|eth0|20.25.13.2|255.255.255.0|Host Spoke2|

# 4. Scripts

## 4.1 R-ISP

enable  
configure terminal  
hostname R-ISP  
!  
interface ethernet0/1  
 ip address 20.25.3.1 255.255.255.252  
 no shutdown  
!  
interface ethernet0/0  
 ip address 20.25.4.1 255.255.255.252  
 no shutdown  
!  
interface ethernet0/2  
 ip address 20.25.5.1 255.255.255.252  
 no shutdown  
!  
do write memory

## 4.2 R-HUB

enable  
configure terminal  
hostname R-HUB  
!  
interface ethernet0/0  
 ip address 20.25.3.2 255.255.255.252  
 no shutdown  
!  
interface ethernet0/1  
 ip address 20.25.11.1 255.255.255.0  
 no shutdown  
!  
ip route 0.0.0.0 0.0.0.0 20.25.3.1  
!  
crypto ikev2 proposal PROP_IKEV2  
 encryption aes-cbc-256  
 integrity sha256  
 group 14  
!  
crypto ikev2 policy POL_IKEV2  
 proposal PROP_IKEV2  
!  
crypto ikev2 keyring KEYS_IKEV2  
 peer TODOS  
  address 0.0.0.0 0.0.0.0  
  pre-shared-key local cisco123  
  pre-shared-key remote cisco123  
!  
crypto ikev2 profile PROF_IKEV2  
 match identity remote address 0.0.0.0 0.0.0.0  
 authentication remote pre-share  
 authentication local pre-share  
 keyring local KEYS_IKEV2  
!  
crypto ipsec transform-set TS_DMVPN esp-aes 256 esp-sha256-hmac  
 mode transport  
!  
crypto ipsec profile PROF_DMVPN  
 set transform-set TS_DMVPN  
 set ikev2-profile PROF_IKEV2  
!  
interface Tunnel0  
 ip address 20.25.10.1 255.255.255.0  
 tunnel source ethernet0/0  
 tunnel mode gre multipoint  
 ip nhrp network-id 1  
 ip nhrp map multicast dynamic  
 ip nhrp redirect  
 tunnel protection ipsec profile PROF_DMVPN  
 no ip split-horizon eigrp 100  
!  
router eigrp 100  
 network 20.25.10.0 0.0.0.255  
 network 20.25.11.0 0.0.0.255  
!  
do write memory

## 4.3 R-SPOKE1

enable  
configure terminal  
hostname R-SPOKE1  
!  
interface ethernet0/0  
 ip address 20.25.4.2 255.255.255.252  
 no shutdown  
!  
interface ethernet0/1  
 ip address 20.25.12.1 255.255.255.0  
 no shutdown  
!  
ip route 0.0.0.0 0.0.0.0 20.25.4.1  
!  
crypto ikev2 proposal PROP_IKEV2  
 encryption aes-cbc-256  
 integrity sha256  
 group 14  
!  
crypto ikev2 policy POL_IKEV2  
 proposal PROP_IKEV2  
!  
crypto ikev2 keyring KEYS_IKEV2  
 peer HUB  
  address 0.0.0.0 0.0.0.0  
  pre-shared-key local cisco123  
  pre-shared-key remote cisco123  
!  
crypto ikev2 profile PROF_IKEV2  
 match identity remote address 0.0.0.0 0.0.0.0  
 authentication remote pre-share  
 authentication local pre-share  
 keyring local KEYS_IKEV2  
!  
crypto ipsec transform-set TS_DMVPN esp-aes 256 esp-sha256-hmac  
 mode transport  
!  
crypto ipsec profile PROF_DMVPN  
 set transform-set TS_DMVPN  
 set ikev2-profile PROF_IKEV2  
!  
interface Tunnel0  
 ip address 20.25.10.2 255.255.255.0  
 tunnel source ethernet0/0  
 tunnel mode gre multipoint  
 ip nhrp network-id 1  
 ip nhrp map 20.25.10.1 20.25.3.2  
 ip nhrp map multicast 20.25.3.2  
 ip nhrp nhs 20.25.10.1  
 ip nhrp shortcut  
 tunnel protection ipsec profile PROF_DMVPN  
!  
router eigrp 100  
 network 20.25.10.0 0.0.0.255  
 network 20.25.12.0 0.0.0.255  
!  
do write memory

## 4.4 R-SPOKE2

enable  
configure terminal  
hostname R-SPOKE2  
!  
interface ethernet0/0  
 ip address 20.25.5.2 255.255.255.252  
 no shutdown  
!  
interface ethernet0/1  
 ip address 20.25.13.1 255.255.255.0  
 no shutdown  
!  
ip route 0.0.0.0 0.0.0.0 20.25.5.1  
!  
crypto ikev2 proposal PROP_IKEV2  
 encryption aes-cbc-256  
 integrity sha256  
 group 14  
!  
crypto ikev2 policy POL_IKEV2  
 proposal PROP_IKEV2  
!  
crypto ikev2 keyring KEYS_IKEV2  
 peer HUB  
  address 0.0.0.0 0.0.0.0  
  pre-shared-key local cisco123  
  pre-shared-key remote cisco123  
!  
crypto ikev2 profile PROF_IKEV2  
 match identity remote address 0.0.0.0 0.0.0.0  
 authentication remote pre-share  
 authentication local pre-share  
 keyring local KEYS_IKEV2  
!  
crypto ipsec transform-set TS_DMVPN esp-aes 256 esp-sha256-hmac  
 mode transport  
!  
crypto ipsec profile PROF_DMVPN  
 set transform-set TS_DMVPN  
 set ikev2-profile PROF_IKEV2  
!  
interface Tunnel0  
 ip address 20.25.10.3 255.255.255.0  
 tunnel source ethernet0/0  
 tunnel mode gre multipoint  
 ip nhrp network-id 1  
 ip nhrp map 20.25.10.1 20.25.3.2  
 ip nhrp map multicast 20.25.3.2  
 ip nhrp nhs 20.25.10.1  
 ip nhrp shortcut  
 tunnel protection ipsec profile PROF_DMVPN  
!  
router eigrp 100  
 network 20.25.10.0 0.0.0.255  
 network 20.25.13.0 0.0.0.255  
!  
do write memory

## 4.5 Hosts

PC-HUB> ip 20.25.11.2/24 20.25.11.1  
PC-SPOKE1> ip 20.25.12.2/24 20.25.12.1  
PC-SPOKE2> ip 20.25.13.2/24 20.25.13.1

# 5. Verificación

## 5.1 Ping y Traceroute Spoke-a-Spoke

PC-SPOKE1> ping 20.25.11.2  
PC-SPOKE1> trace 20.25.13.2  
1  20.25.10.1  (Hub — Redirect enviado)  
2  20.25.10.3  (Spoke2 — shortcut instalado)  
3  20.25.13.2  (PC-SPOKE2)

<img width="705" height="175" alt="ping spoke1 a hub" src="https://github.com/user-attachments/assets/8d8c1c70-6b0e-48d8-82d1-f5c00a3feade" />

<img width="1101" height="185" alt="trace spoke a spoke" src="https://github.com/user-attachments/assets/fdab33ef-028b-47e7-b95c-23792500bb47" />


|---|
||

## 5.2 show ip nhrp en R-SPOKE1

R-SPOKE1# show ip nhrp  
20.25.10.1/32 via 20.25.10.1  
  Tunnel0 created 00:01:14, never expire  
  Type: static, Flags: used nhop rib nho  
  NBMA address: 20.25.3.2  <- shortcut Fase 3

<img width="509" height="122" alt="nhrp 8" src="https://github.com/user-attachments/assets/64b253be-d3bd-4364-aea7-e215d05f3aff" />

|---|
||

## 5.3 show crypto ikev2 sa en R-HUB

R-HUB# show crypto ikev2 sa  
1  20.25.3.2/500  20.25.4.2/500  READY  <- SPOKE1  
2  20.25.3.2/500  20.25.5.2/500  READY  <- SPOKE2

<img width="1110" height="391" alt="ikev2" src="https://github.com/user-attachments/assets/70339569-f906-40ba-9922-fc90c8586a3d" />

|---|
||

# 6. Troubleshooting

|**Síntoma**|**Causa**|**Solución**|
|---|---|---|
|Fase 3 no funciona|redirect/shortcut faltante|ip nhrp redirect en Hub + ip nhrp shortcut en Spokes|
|HALF-OPEN IKEv2|match identity incorrecto|match identity remote address 0.0.0.0 0.0.0.0|
|Spokes no registran|nhrp nhs incorrecto|ip nhrp nhs 20.25.10.1 en Spokes|

# 7. Conclusión

DMVPN Fase 3 + IKEv2 es la combinación más avanzada. ip nhrp redirect + ip nhrp shortcut permiten comunicación S2S sin restricciones de routing del Hub. IKEv2 con Keyring wildcard gestiona la autenticación dinámica.

|   |
|---|
|RESULTADO: NHRP Shortcut activo, múltiples READY en IKEv2, túneles S2S directos Fase 3.|

Heldry Terrero — Matrícula: 2025-0719 — Seguridad de Redes — Junio 2026

Link del Video: [https://youtu.be/Wtr1TZ3b9hk](https://youtu.be/Wtr1TZ3b9hk)  
  

Link del GitHub: https://github.com/HeldryRoot/DMVPN-Fase-3-Hub-y-Spoke-con-IKEv2
