# 21 — DHCP

## IDEA CENTRAL

DHCP entrega automáticamente los **cuatro parámetros** que un host necesita para conectarse: IP, máscara, gateway y DNS. Sin él, habría que configurar todo a mano.

## 21.1 PARÁMETROS

| Para | Parámetro |
|---|---|
| Conectarse a la red local | **IP** única. |
| Conectarse a la red local | **Máscara** de red. |
| Salir a otras redes | **Gateway** por defecto. |
| Usar servicios | Servidor(es) **DNS**. |

## 21.2 FORMAS DE OBTENERLOS

| Forma | Cómo | Problema |
|---|---|---|
| **Estática** | Configuración manual | Difícil de mantener, no escala, no hay movilidad. |
| **Dinámica** | RARP, ICMP, BOOTP, DHCP | Necesita servidor. |

## 21.3 QUÉ ES DHCP

- Protocolo **helper** de IP.
- Se monta sobre **UDP**: cliente 68 (`bootpc`), servidor 67 (`bootps`).
- Se suele considerar de **aplicación** porque usa UDP.
- Sirve para IPv4 e IPv6.
- Al arrancar, el host solo tiene acceso **broadcast** a la red local.
- Hay uno o más **servidores DHCP** en la red.
- El servidor asigna los valores y los **reserva por un tiempo** (*lease*).

## 21.4 MENSAJES

| Mensaje | Para qué |
|---|---|
| **Discover** | Cliente busca servidor. Broadcast. |
| **Offer** | Servidor ofrece parámetros. Unicast o broadcast. |
| **Request** | Cliente pide formalmente la oferta. Broadcast. |
| **ACK** | Servidor confirma. |
| **NAK** | Servidor rechaza. |
| **Release** | Cliente libera la IP. |

**DORA:** Discover → Offer → Request → Ack.

Discover y Request van por **broadcast** porque el cliente todavía no tiene IP. Offer suele ir unicast, pero puede ir broadcast si el cliente aún no puede procesar unicast.

## TRAMPAS

- DHCP **no** es lo mismo que DNS: DHCP da parámetros; DNS resuelve nombres.
- DHCP usa UDP, no TCP.
- Discover y Request son broadcast; Offer puede ser unicast.
- La IP se presta por un tiempo; no es para siempre.
- Sin gateway no se sale de la red local, aunque haya IP y máscara.
