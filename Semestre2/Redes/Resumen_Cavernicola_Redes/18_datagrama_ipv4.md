# 18 — DATAGRAMA IPv4

## IDEA CENTRAL

El datagrama IPv4 tiene una cabecera de **20 bytes** (sin opciones) y una carga útil. Los campos clave son versión, longitud, TTL, protocolo, checksum y direcciones.

## 18.1 CAMPOS

| Campo | Bits | Función |
|---|---:|---|
| **Versión** | 4 | Versión de IP (4). |
| **Longitud de cabecera (IHL)** | 4 | Cuántos bytes tiene la cabecera; típico 20. |
| **Tipo de servicio (TOS)** | 8 | Diferenciar tipos de datagramas. |
| **Longitud total** | 16 | Cabecera + datos; máximo teórico 65.535 bytes. |
| **Identificación** | 16 | Identifica fragmentos de un mismo datagrama. |
| **Flags** | 3 | Bit 0, **DF** (no fragmentar), **MF** (más fragmentos). |
| **Desplazamiento de fragmentación** | 13 | Posición del fragmento, en unidades de 8 bytes. |
| **TTL** | 8 | Saltos restantes; se decrementa en cada router. |
| **Protocolo** | 8 | Protocolo superior: 6 = TCP, 17 = UDP, 1 = ICMP. |
| **Checksum de cabecera** | 16 | Detecta errores solo en la cabecera. |
| **IP origen** | 32 | Emisor. |
| **IP destino** | 32 | Destino final. |
| **Opciones** | variable | Extiende la cabecera; casi no se usa. |
| **Datos** | variable | Segmento TCP/UDP, mensaje ICMP, etc. |

## 18.2 DETALLES

- **Longitud total:** 16 bits → máximo teórico 65.535 bytes. En la práctica, casi siempre ≤1500 para entrar en Ethernet.
- **TTL:** si llega a 0, el router descarta y avisa con ICMP.
- **Protocolo:** se usa para **mux/demux** hacia TCP, UDP o ICMP.
- **Checksum:** complemento a 1 de la suma de pares de 2 bytes; solo cubre la cabecera. Los routers lo recalculan porque el TTL cambia.
- **Opciones:** hacen la cabecera variable y complican el procesamiento; **IPv6 las eliminó**.

## 18.3 FRAGMENTACIÓN

- Ocurre si el datagrama supera la **MTU** del enlace.
- Los fragmentos se arman en múltiplos de **8 bytes**.
- El offset se expresa en unidades de 8 bytes.
- Cada fragmento lleva su cabecera IP.
- El **reensamblado** se hace en el **destino**, no en los routers.
- Si un fragmento se pierde, se pierde todo el datagrama.

## TRAMPAS

- El checksum IPv4 cubre **solo la cabecera**, no los datos.
- TTL no es tiempo: es saltos.
- La fragmentación es de IP; TCP no fragmenta, segmenta.
- El offset se mide en bloques de 8 bytes, no en bytes.
- IPv6 **no** fragmenta en routers; solo los extremos.
