# 04 — PROTOCOLOS DE ACCESO MÚLTIPLE

## IDEA CENTRAL

En un enlace **de difusión**, varios nodos comparten el canal. Si transmiten a la vez, las señales **colisionan** y se vuelven ininteligibles. Los protocolos MAC deciden **quién transmite y cuándo**.

## 4.1 TIPOS DE ENLACE

| Enlace | Quién transmite | Ejemplos |
|---|---|---|
| Punto a punto | Un emisor, un receptor | PPP, HDLC |
| Difusión | Varios nodos comparten el medio | Ethernet, LAN inalámbrica |

## 4.2 PROTOCOLO IDEAL

- Reparte **R/M** a cada uno de los M nodos (R = velocidad del canal).
- Es **descentralizado**.
- Es **simple**.

Ningún protocolo real cumple todo.

## 4.3 PARTICIONAMIENTO DE CANAL

Se divide el canal en porciones fijas.

### TDM (división en el tiempo)

- El tiempo se divide en **marcos** y estos en **particiones**.
- Cada nodo tiene su partición; transmite solo en ella.
- Ventajas: equitativo, alcanza R/M.
- Desventajas: si solo un nodo quiere transmitir, igual espera su turno y su promedio es R/M.

### FDM (división en frecuencia)

- El canal se divide en **M bandas** de R/M.
- Cada nodo tiene su frecuencia.
- Comparte ventajas y desventajas con TDM.

### CDMA (división por código)

- Cada nodo tiene un **código único**.
- Varios pueden transmitir a la vez; el receptor decodifica usando el código.
- Muy usado en telefonía inalámbrica.

## 4.4 ACCESO ALEATORIO

Todos pueden transmitir a máxima velocidad. Si colisionan, esperan un tiempo aleatorio y reintentan.

### ALOHA con particiones (slotted ALOHA)

Supuestos:

- Tramas de **L bits**.
- Tiempo dividido en **particiones de L/R**.
- Se transmite solo al inicio de una partición.
- Nodos **sincronizados**.
- Si colisionan, todos lo detectan.

Funcionamiento:

1. Espera al inicio de la próxima partición y transmite.
2. Si no hubo colisión, listo.
3. Si hubo colisión, retransmite en cada partición siguiente con probabilidad **p**.

Ventajas: descentralizado, velocidad máxima. Desventaja: ineficiente; con N → ∞, la eficiencia ronda el **37%**.

**ALOHA puro** no usa particiones ni sincronización.

### CSMA (sondeo de portadora)

Dos reglas:

1. **Escuchar antes de transmitir.** Si hay actividad, espera un tiempo aleatorio y vuelve a escuchar.
2. **Detectar colisión** (en CSMA/CD): si su transmisión interfiere con otra, aborta y reintenta.

Aun escuchando puede haber colisión por el **retardo de propagación**: un nodo lejano todavía no recibió la señal y cree que el canal está libre.

### CSMA vs CSMA/CD

| | CSMA | CSMA/CD |
|---|---|---|
| Escucha antes | Sí | Sí |
| Detecta colisión | No | Sí |
| Al colisionar | Sigue transmitiendo | Aborta |
| Uso | — | Ethernet clásico |

CSMA/CD gana porque no desperdicia ancho de banda enviando tramas dañadas completas.

## 4.5 TOMA DE TURNOS

### Sondeo (polling)

- Un **maestro** autoriza a cada nodo en **round robin**.
- No hay colisiones ni particiones vacías.
- Desventajas: **retardo de sondeo** y **punto único de falla**.
- Ejemplo: Bluetooth.

### Paso de testigo (token passing)

- Circula una trama especial, el **testigo**.
- El nodo que lo tiene transmite hasta un límite; si no tiene nada, lo pasa.
- Desventaja: si un nodo retiene el testigo, el canal queda inutilizable.

## TRAMPAS

- **CSMA no detecta colisiones**; CSMA/CD sí.
- ALOHA con particiones necesita sincronización; el puro no.
- TDM/FDM son justos pero desperdician si hay poco tráfico.
- El sondeo elimina colisiones, pero agrega un punto único de falla.
