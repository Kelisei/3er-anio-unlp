# 03 — CORRECCIÓN DE ERRORES

## IDEA CENTRAL

A los datos **D** se les agregan bits extra de detección/corrección **EDC**. Se envía `D + EDC` en la trama. El receptor recalcula y compara: si no coincide, hubo error. No siempre se detecta todo.

## 3.1 PARIDAD SIMPLE

Se agrega **1 bit** para que la cantidad de 1s sea par o impar.

| Tipo | Regla |
|---|---|
| Paridad par | Total de 1s (incluido el bit) par. |
| Paridad impar | Total de 1s impar. |

**Problema:** si cambian una cantidad **par** de bits, la paridad sigue coincidiendo y el error no se detecta. Peor con errores en **ráfaga**.

## 3.2 PARIDAD BIDIMENSIONAL

Se calcula paridad por **filas y columnas**.

- **1 error:** falla la paridad de su fila y de su columna → se sabe dónde está y se corrige.
- **2 errores:** se detectan, pero no siempre se pueden corregir.

Esto es **FEC (Forward Error Correction)**: el receptor corrige sin pedir retransmisión. Se usa en CD, reduce retransmisiones y evita el RTT del NAK.

## 3.3 CHECKSUM

Se tratan los datos como enteros de **K bits** y se suman. El resultado (o su complemento) viaja como checksum.

- Internet usa enteros de **16 bits** y **complemento a 1**.
- Ventajas: poca sobrecarga, poco espacio, rápido en software.
- Desventaja: más débil que CRC.

## 3.4 CRC (COMPROBACIÓN DE REDUNDANCIA CÍCLICA)

También llamados **códigos polinómicos**: la cadena de bits se ve como un polinomio con coeficientes 0 y 1.

**Acuerdo:**

- Emisor y receptor eligen un **generador G** de `r + 1` bits, con el bit más significativo en 1.
- El emisor calcula **r bits R** y los concatena a D para que `D·2^r + R` sea divisible por G.
- El receptor divide y, si el resto **no es 0**, hay error.

**Aritmética:** módulo 2, sin acarreo. Suma y resta son **XOR**.

```
R = resto de (D · 2^r) / G
```

Se usan generadores predefinidos de 8, 12, 16 y 32 bits. El más conocido es **CRC-32**.

## 3.5 COMPARACIÓN

| Técnica | Detecta | Corrige | Costo |
|---|---|---|---|
| Paridad simple | Errores impares | No | Muy bajo |
| Paridad bidimensional | Sí | 1 error | Medio |
| Checksum | Bastante | No | Bajo |
| **CRC** | Muy fuerte | No | Hardware |

## TRAMPAS

- Paridad simple **no** detecta una cantidad par de bits errados.
- CRC detecta, pero **no corrige**.
- FEC corrige en el receptor; no es lo mismo que retransmitir.
- El CRC se calcula con XOR, no con suma con acarreo.
