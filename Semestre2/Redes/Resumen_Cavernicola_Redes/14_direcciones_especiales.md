# 14 — DIRECCIONES ESPECIALES Y PRIVADAS

## IDEA CENTRAL

Hay direcciones que **no se asignan a hosts normales**: loopback, red, broadcast, “este host”. Y hay rangos **privados** que no se rutean por Internet.

## 14.1 ESPECIALES

| Dirección | Qué es |
|---|---|
| `127.0.0.0/8` | **Loopback**: se queda en la máquina. La más usada: `127.0.0.1` (localhost). |
| Dirección de **red** | La primera de la subred; hostid todo en **0**. Ej.: `172.16.0.0`. |
| **Directed broadcast** | La última; hostid todo en **1**. Ej.: `172.16.255.255`. |
| **Limited broadcast** | `255.255.255.255`: todo en 1, no sale de la red local. |
| `0.0.0.0` | “Este host”, cuando todavía no tiene IP. Se usa en DHCP/BOOTP. |

## 14.2 PRIVADAS

No tienen significado global ni son únicas. Se usan en intranets y necesitan **NAT** para salir a Internet. Los routers de borde las filtran.

| Rango | Bloques |
|---|---|
| `10.0.0.0 – 10.255.255.255` | 1 clase A (`10.0.0.0/8`). |
| `172.16.0.0 – 172.31.255.255` | 16 clases B (`172.16.0.0/12`). |
| `192.168.0.0 – 192.168.255.255` | 256 clases C (`192.168.0.0/16`). |

## 14.3 DIRECCIONES DE RED Y BROADCAST

- **Dirección de red:** identifica al grupo; no se asigna a un host.
- **Broadcast dirigido:** llega a todos los hosts de una subred remota.
- **Broadcast limitado:** `255.255.255.255`, se queda en el segmento local.

## TRAMPAS

- `127.0.0.1` no sale de la máquina.
- `0.0.0.0` no es una IP válida de destino en Internet.
- Las privadas **no** son únicas globalmente; por eso hace falta NAT.
- La dirección de red y la de broadcast **no** se asignan a hosts.
