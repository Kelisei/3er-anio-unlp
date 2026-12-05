# 06 — DIRECCIONAMIENTO DE CAPA DE ENLACE

## IDEA CENTRAL

La dirección de capa de enlace —**MAC**— identifica una **interfaz** dentro de la LAN. Es plana, permanente y no tiene nada que ver con la ubicación en Internet.

## 6.1 NOMBRES

Se le dice:

- Dirección **LAN**.
- Dirección **física**.
- Dirección **MAC** (el nombre más usado).

## 6.2 FORMATO

- **6 bytes** (48 bits).
- Se escribe en **hexadecimal**: `AA-BB-CC-DD-EE-FF`.
- Diseñada para ser **permanente y única**.
- Los fabricantes compran rangos a la **IEEE** para garantizar unicidad.

## 6.3 PROPIEDADES

| Propiedad | MAC | IP |
|---|---|---|
| Estructura | Plana | Jerárquica |
| Cambia | Nunca | Sí, según la red |
| Alcance | LAN | Internet |
| Asignación | Fabricante | Administrador / DHCP |

## 6.4 FUNCIONAMIENTO

1. El emisor arma la trama con la **MAC destino**.
2. La envía a la LAN.
3. En una LAN de difusión, **todos** los adaptadores la reciben.
4. Cada uno compara la MAC destino con la propia.
5. Solo el que coincide extrae el datagrama.

**Broadcast:** `FF-FF-FF-FF-FF-FF` llega a todos.

## TRAMPAS

- MAC **no** indica en qué red está el host.
- MAC **no** cambia al cambiar de red; la IP sí.
- El adaptador filtra por MAC, pero en difusión igual recibe la trama.
- `FF-FF-FF-FF-FF-FF` es broadcast de enlace, no de red.
