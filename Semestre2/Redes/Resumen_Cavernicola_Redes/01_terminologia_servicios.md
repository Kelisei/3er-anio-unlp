# 01 — TERMINOLOGÍA Y SERVICIOS

## IDEA CENTRAL

La capa de enlace define **cómo se arma una trama**, **quién puede transmitir** y **qué se hace al recibirla**. Su unidad es la **trama** y su alcance es el **enlace**, no la red entera.

## 1.1 TERMINOLOGÍA

| Término | Qué es |
|---|---|
| **Nodo** | Cualquier host o router. |
| **Enlace** | Canal de comunicación entre nodos vecinos. |
| **Trama** | Unidad de datos de la capa de enlace. |

Un enlace puede ser **punto a punto** (un emisor, un receptor) o **de difusión** (varios nodos comparten el medio).

## 1.2 SERVICIOS QUE PROPORCIONA

- **Formato de paquetes:** define campos y acciones al enviar/recibir.
- **Transporte de datagramas:** encapsula datagramas de red sin importar el protocolo (Ethernet, PPP, WAN).
- **Entramado:** cada trama encapsula un datagrama y agrega cabecera (y a veces cola).
- **Acceso al enlace:** el protocolo **MAC** fija las reglas para transmitir.
- **Entrega fiable:** solo en enlaces con muchos errores; usa ACK y retransmisión. En fibra suele no implementarse.
- **Control de flujo:** evita desbordar el buffer del receptor.
- **Detección de errores:** agrega bits de control; suele hacerse en hardware.
- **Corrección de errores:** además de detectar, ubica y corrige el bit errado.
- **Semiduplex / full duplex:** se puede transmitir en ambos sentidos; full duplex permite hacerlo a la vez.

## 1.3 QUÉ NO HACE

- No decide rutas entre redes: eso es capa de red.
- No garantiza entrega extremo a extremo: como mucho, entrega fiable en el enlace.
- No es responsable de la retransmisión si el protocolo de enlace no la implementa; eso queda para transporte (TCP/QUIC).

## TRAMPAS

- **Trama ≠ paquete:** la trama envuelve al datagrama.
- **Enlace ≠ red:** el enlace termina en el nodo vecino.
- **Entrega fiable** no es obligatoria; Ethernet no la tiene.
- **Control de flujo** no es control de congestión.
