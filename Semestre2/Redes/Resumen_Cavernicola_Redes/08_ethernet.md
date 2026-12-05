# 08 — ETHERNET

## IDEA CENTRAL

Ethernet es la LAN más usada. Su éxito se explica por barata, simple, rápida y con hardware accesible. La trama tiene campos fijos y el acceso se resuelve con **CSMA/CD** cuando hay hubs.

## 8.1 POR QUÉ GANÓ

1. **Establecimiento temprano:** los administradores la conocían.
2. **Costo y complejidad:** más barata y simple que Token Ring, FDDI y ATM.
3. **Velocidad:** igual o superior.
4. **Hardware accesible:** se popularizó hasta en casas.

Creada en **1970**. En los 90 adoptó topología en **estrella** con **hubs**. En 2000 el hub fue reemplazado por el **switch**, que eliminó las colisiones.

## 8.2 TRAMA ETHERNET

| Campo | Tamaño | Función |
|---|---:|---|
| Preámbulo | 8 bytes | Sincronización y aviso de inicio. |
| MAC destino | 6 bytes | Adaptador de destino. |
| MAC origen | 6 bytes | Adaptador de origen. |
| Tipo | 2 bytes | Protocolo de capa 3 (IPv4, IPv6…). |
| Datos | 46–1500 bytes | Datagrama IP. |
| CRC | 4 bytes | Detección de errores. |

**Preámbulo:**

- Primeros **7 bytes** en `10101010`: sincronizan los relojes.
- Octavo byte `10101011`: los dos 1s avisan que empieza la trama.

**MTU:** 1500 bytes. Si el datagrama es más grande, se fragmenta.

**Trama mínima:** 64 bytes. Si los datos son menos de 46, se rellena.

## 8.3 BANDA BASE Y MANCHESTER

- Ethernet usa **banda base**: señal digital directa al canal, sin modular a otra frecuencia.
- En 10BASE-T se usa codificación **Manchester**:
  - `1` → transición de alto a bajo.
  - `0` → transición de bajo a alto.
- La transición en medio de cada bit sincroniza los relojes. Es de capa física, pero clave para que Ethernet funcione.

## 8.4 SERVICIO SIN CONEXIÓN Y NO FIABLE

- El adaptador receptor verifica el **CRC**.
- **No** envía ACK ni NAK.
- El emisor no sabe si la trama llegó.
- Es barato y rápido; la recuperación queda para **TCP/QUIC**.

## 8.5 CSMA/CD EN ETHERNET

Con hubs, todos comparten el medio y hace falta acceso múltiple.

1. Si el canal está libre **96 periodos de bit**, transmite.
2. Si está ocupado, espera a que se libere.
3. Mientras transmite, escucha.
4. Si detecta colisión, aborta y envía una señal **jam** de 48 bits.
5. Espera un tiempo aleatorio (**backoff**) y reintenta.

### Backoff exponencial

- `K` aleatorio en `{0, 1, …, 2^m − 1}`.
- `m = min(n, 10)`, con `n` = número de colisiones.
- Espera `K × 512` periodos de bit.

A 10 Mbps, un periodo de bit dura **0.1 µs**:

| Colisión | K | Espera máxima |
|---:|---|---:|
| 1.ª | 0–1 | 51.2 µs |
| 2.ª | 0–3 | 153.6 µs |
| 3.ª | 0–7 | 358.4 µs |
| 10.ª | 0–1023 | ~52 ms |

Cuantas más colisiones, más grande el rango: baja la probabilidad de volver a chocar.

### Eficiencia

```
Eficiencia ≈ 1 / (1 + 5 · d_prop / d_trans)
```

Si la propagación tiende a 0, la eficiencia tiende a 1. En LAN con retardo chico, CSMA/CD es casi 100% y mucho mejor que ALOHA con particiones.

## TRAMPAS

- Ethernet **no** es confiable: no hay ACK de enlace.
- **CSMA/CD** solo aplica con hubs/half-duplex; con switch/full-duplex no hay colisiones.
- El CRC detecta, no corrige.
- MTU 1500 es del payload; la trama completa es más grande.
- La trama mínima de 64 bytes incluye relleno.
