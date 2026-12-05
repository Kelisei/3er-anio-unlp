# 16 — SUBNETTING (FLSM Y VLSM)

## IDEA CENTRAL

Subnetting es **dividir una red en subredes** tomando bits prestados de la parte de host. Se agrega una **máscara** para saber qué bits son red/subred y qué bits son host.

## 16.1 CÓMO FUNCIONA

- Se toma una parte del **hostid**; nunca del **netid**.
- Se agrega una **máscara** de 32 bits.
- La subred se obtiene con un **AND** entre IP y máscara.

```
IP:      192.168.1.10   11000000.10101000.00000001.00001010
Máscara: 255.255.255.0  11111111.11111111.11111111.00000000
AND:     192.168.1.0    → dirección de red
```

## 16.2 ESTRUCTURA

```
[ red ][ subred ][ host ]
```

- **Máscara:** 1 en red y subred; 0 en host.
- Notación decimal: `255.255.255.192`.
- Notación hexadecimal: `0xff ff ff c0`.
- Notación de prefijo: `/26` (cantidad de 1s desde la izquierda).

**Máscaras por defecto:**

| Clase | Máscara | Prefijo |
|---|---|---|
| A | `255.0.0.0` | /8 |
| B | `255.255.0.0` | /16 |
| C | `255.255.255.0` | /24 |

## 16.3 FÓRMULAS

| Qué | Fórmula | Qué significa |
|---|---|---|
| Subredes | `2^n` | n = bits prestados. |
| Hosts por subred | `2^h − 2` | h = bits de host; se restan red y broadcast. |
| Subredes útiles | `2^n` | Hoy no se restan 2. |

**Ejemplo:** red clase C `/24`, máscara `/26`:

- Se prestan 2 bits → `2^2 = 4` subredes.
- Quedan 6 bits de host → `2^6 − 2 = 62` hosts útiles.

## 16.4 FLSM (máscara fija)

- **Todas** las subredes tienen la misma máscara.
- Todas tienen la misma cantidad de direcciones.
- Sigue desperdiciando, aunque menos.

**Ejemplo:** `192.168.1.0/24` dividido en `/25`:

| Subred | Rango | Hosts útiles |
|---|---|---:|
| 1 | `192.168.1.0 – 192.168.1.127` | 126 |
| 2 | `192.168.1.128 – 192.168.1.255` | 126 |

## 16.5 VLSM (máscara variable)

- Cada subred tiene la máscara que necesita.
- Optimiza el espacio; casi no desperdicia.
- **Mecanismo:**
  1. Calcular la máscara para la subred de **mayor** cantidad de hosts.
  2. Asignar todas las que se puedan con el menor desperdicio.
  3. Si quedan segmentos, repetir desde 1.

**Ejemplo:** `192.168.1.0/24` con 50, 20, 10 y 5 hosts.

| Subred | Hosts | h | Máscara | Rango | Útiles |
|---|---:|---:|---|---|---:|
| 1 | 50 | 6 | `/26` = `255.255.255.192` | `.0 – .63` | 62 |
| 2 | 20 | 5 | `/27` = `255.255.255.224` | `.64 – .95` | 30 |
| 3 | 10 | 4 | `/28` = `255.255.255.240` | `.96 – .111` | 14 |
| 4 | 5 | 3 | `/29` = `255.255.255.248` | `.112 – .119` | 6 |

## TRAMPAS

- La cantidad de **subredes** es `2^n`; la de **hosts útiles**, `2^h − 2`.
- No se pueden prestar bits del netid.
- La dirección de red y la de broadcast no se asignan.
- En VLSM se empieza por la subred **más grande**, no por la primera.
- `/26` no significa 26 hosts: significa 26 bits de máscara.
