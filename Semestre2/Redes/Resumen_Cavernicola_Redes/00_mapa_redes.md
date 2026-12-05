# 00 — MAPA DE REDES

## IDEA CENTRAL

Redes se entiende como una cadena de problemas:

1. **Capa de enlace:** llevar una trama de un nodo al vecino.
2. **Capa de red:** llevar un datagrama de un extremo a otro, pasando por varios vecinos.

Todo lo demás son mecanismos para que eso funcione: detectar errores, decidir quién transmite, direccionar, reenviar y traducir direcciones.

## LAS DOS MITADES

| | Capa de enlace | Capa de red |
|---|---|---|
| PDU | Trama | Paquete / datagrama IP |
| Alcance | Salto a salto | Extremo a extremo |
| Dirección | MAC (plana) | IP (jerárquica) |
| Dispositivo | Switch / bridge | Router |
| Entrega | En el enlace | A través de varias redes |

**Regla de oro:** MAC mueve la trama hasta el próximo salto; IP decide el camino completo. Para salir de la subred, la trama va a la MAC del **router**, no a la del destino final.

## RECORRIDO DE UN PAQUETE

1. La aplicación genera datos; transporte los segmenta.
2. Red arma el datagrama IP con origen y destino.
3. Enlace lo encapsula en una trama con MAC origen y MAC destino.
4. El switch la reenvía dentro de la LAN.
5. El router la recibe, quita la trama, mira la IP destino y la vuelve a encapsular con nuevas MAC.
6. Repite hasta llegar al host destino.

## CONFUSIONES QUE CUESTAN PUNTOS

| Confusión | Corrección |
|---|---|
| “MAC e IP son lo mismo” | MAC es física/plana/salto a salto; IP es lógica/jerárquica/extremo a extremo. |
| “El switch separa broadcast” | El switch separa **dominios de colisión**; el router separa **broadcast** (salvo VLAN). |
| “CSMA/CD detecta colisiones siempre” | Solo en half-duplex. En full-duplex no hay colisiones. |
| “TTL es tiempo” | Es cantidad de saltos. |
| “IPv6 es IPv4 con más bits” | No son compatibles; cambia cabecera, direccionamiento y funcionamiento. |
| “NAT da seguridad” | NAT traduce direcciones; la seguridad la da el firewall. |
| “Subnetting resta 2 siempre” | Se restan 2 para hosts útiles; la cantidad de subredes es 2^n. |

## ORDEN DE LECTURA

- **01–11:** enlace.
- **12–23:** red.

No hay atajos: si no entendés subnetting, ruteo se vuelve memorizar tablas.
