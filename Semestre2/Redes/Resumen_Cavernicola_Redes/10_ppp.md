# 10 — PPP (PROTOCOLO PUNTO A PUNTO)

## IDEA CENTRAL

PPP es un protocolo de enlace para canales **1 a 1**. Es simple a propósito: entrama, detecta errores y multiplexa protocolos de red, pero **no** corrige errores, no controla flujo y no secuencia.

## 10.1 REQUISITOS

- **Entramado:** delimitar inicio y fin del paquete de red.
- **Transparencia:** no restringir los datos de capa de red.
- **Múltiples protocolos de red:** IP, DECnet, etc., multiplexados sobre un mismo enlace.
- **Muchos tipos de enlace:** serie, fibra, etc.
- **Detección de errores de bit** en las tramas.
- **Pervivencia de la conexión:** detectar y señalar errores del enlace.
- **Negociación de capa de red:** que los extremos aprendan o configuren direcciones (NCP).
- **Simplicidad:** lo más importante.

## 10.2 LO QUE PPP NO HACE

Especificado explícitamente:

- No corrige errores.
- No controla flujo.
- No secuencia.
- No soporta enlaces multipunto.

## 10.3 TRAMA PPP

| Campo | Función |
|---|---|
| **Flag** `01111110` | Inicio y fin de trama. |
| **Address** `11111111` | Dirección fija (no se usa realmente). |
| **Control** `00000011` | Control fijo. |
| **Protocol** | Protocolo de capa superior. |
| **Información** | Datos; por defecto hasta 1500 bytes. |
| **FCS** | CRC de 2 o 4 bytes. |

Los tres primeros campos tienen valores fijos porque la RFC dejó abierta la posibilidad de cambiarlos, pero nunca se hizo.

## 10.4 RELLENADO DE BYTES

Problema: si el patrón `01111110` aparece **dentro** de los datos, el receptor puede confundirlo con el fin de trama.

Solución: **byte stuffing**.

- Si aparece `01111110` en los datos, se antepone un byte de **escape**.
- Si aparece el byte de escape como dato, también se escapa.
- El receptor elimina el escape y reconstruye el dato original.

Es incómodo, pero garantiza transparencia.

## TRAMPAS

- PPP **no** es confiable: detecta errores, no los corrige.
- PPP es punto a punto; no sirve para difusión.
- El flag se escapa si aparece en los datos.
- NCP negocia parámetros de capa de red; LCP configura el enlace.
