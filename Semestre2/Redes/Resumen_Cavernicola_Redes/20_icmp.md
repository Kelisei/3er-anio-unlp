# 20 — ICMP

## IDEA CENTRAL

ICMP es el **helper** de IP para errores y diagnóstico. No transporta datos de usuario ni agrega confiabilidad: avisa qué pasó.

## 20.1 QUÉ ES

- Protocolo auxiliar de IP, de **capa 3**.
- Se **encapsula en IP**.
- No es de transporte: no lleva datos de usuario.
- No hace confiable a IP.
- Podría ser prescindible en IPv4; en IPv6 es obligatorio.
- Funciones: **informes de error** y **diagnóstico**.

## 20.2 FORMATO DEL MENSAJE

| Campo | Función |
|---|---|
| **Tipo** | Clase de mensaje. |
| **Código** | Detalle dentro del tipo. |
| **Cabecera + primeros 8 bytes del datagrama** | Permite identificar el paquete que causó el error. |

## 20.3 MENSAJES

### Echo Request / Echo Reply (ping)

- **Request:** tipo **8**, código 0.
- **Reply:** tipo **0**, código 0.
- Sirve para probar conectividad y medir RTT, pérdida y variación.
- El receptor debe copiar el contenido en el reply.

### Destino inalcanzable (tipo 3)

| Código | Significado |
|---:|---|
| 0 | Red inalcanzable. |
| 1 | Host inalcanzable. |
| 2 | Protocolo inalcanzable. |
| 3 | Puerto inalcanzable (no hay proceso UDP escuchando). |
| 13 | Filtrado por firewall/ACL. |

### TTL expirado (tipo 11)

- Se genera cuando el TTL llega a 0 antes del destino.
- Evita que los paquetes circulen para siempre.
- **Traceroute** lo usa para descubrir la ruta.
- TTL máximo: 255.

### Route Redirect (tipo 5)

- El router avisa que hay una ruta más directa.
- El emisor actualiza su tabla para futuros envíos.

### Source Quench (tipo 4)

- Pedía al emisor bajar la tasa por congestión.
- **Obsoleto**: hoy lo hace TCP.

### Address Mask (tipos 17 y 18)

- Request (17) pide la máscara de subred.
- Reply (18) la devuelve.

### Timestamp (tipos 13 y 14)

- Request (13) pide la hora.
- Reply (14) devuelve la hora del receptor.
- Sirve para sincronizar relojes.

## TRAMPAS

- ICMP **no** hace confiable a IP.
- ICMP no es un protocolo de transporte.
- Ping usa tipo 8/0, no tipo 3.
- TTL expirado es tipo 11; destino inalcanzable es tipo 3.
- Source Quench está obsoleto.
