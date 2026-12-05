# 11 — MPLS

## IDEA CENTRAL

MPLS acelera el reenvío con **etiquetas de longitud fija** en vez de mirar la IP destino en cada router. No reemplaza el ruteo IP: lo complementa.

## 11.1 QUÉ ES

**Conmutación de Etiquetas Multiprotocolo (MPLS):**

- Inserta una **cabecera MPLS** entre la capa de enlace (Ethernet, PPP) y la de red (IP).
- Los routers MPLS —**LSR**, label switching routers— reenvían por **etiqueta**, sin analizar la IP.
- La etiqueta tiene longitud fija y significado local por salto.

## 11.2 VENTAJAS

- Reenvío más rápido.
- **Ingeniería de tráfico:** rutas personalizadas.
- **Restauración rápida** de caminos.
- **VPN** de capa 2/3.
- Gestión de prioridades y QoS.

## 11.3 DÓNDE ESTÁ

```
[ Ethernet / PPP ] → [ MPLS ] → [ IP ]
```

No es una capa nueva del modelo OSI; se suele ubicar **entre enlace y red**.

## TRAMPAS

- MPLS **no** elimina IP: lo complementa.
- La etiqueta no es una dirección global; es local al router.
- MPLS no es lo mismo que una VLAN: la VLAN separa LAN, MPLS conmuta etiquetas en la WAN del proveedor.
