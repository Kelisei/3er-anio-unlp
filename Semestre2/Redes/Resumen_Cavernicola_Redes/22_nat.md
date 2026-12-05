# 22 — NAT

## IDEA CENTRAL

NAT traduce direcciones **privadas** a **públicas** para que una red interna pueda salir a Internet. NAPT además traduce puertos para que muchas sesiones compartan una sola IP.

## 22.1 NAT BÁSICO

- Traduce de un espacio privado a uno público.
- Se usa en redes **stub** (una sola salida).
- Hay que mantener una **tabla de traducciones**.
- Es **one-to-one**: una IP privada ↔ una IP pública.
- Permite acceso en **ambas direcciones**.

| Forma | Cómo | Costo |
|---|---|---|
| **Estática** | Una IP pública fija por cada privada. | Necesita tantas públicas como privadas. |
| **Dinámica** | Pool de públicas asignadas bajo demanda. | Necesita timers por entrada; limita sesiones simultáneas. |

## 22.2 NAPT (PAT)

**Network Address Port Translation** o **Port Address Translation**:

- Es **one-to-many**.
- Usa **puertos** (o el identificador ICMP) para distinguir sesiones.
- En la tabla guarda protocolo, IP y puertos origen/destino.
- Intenta conservar el puerto origen; si está ocupado, lo cambia por otro libre.
- “Viola” la división en capas, porque mira información de transporte.

**Alternativas:**

| Tipo | Cómo |
|---|---|
| **Dinámico sobre pool** | Usa un pool de IPs públicas y hace PAT. |
| **Overload / masquerade** | Usa una sola IP externa y multiplexa por puerto. |

## 22.3 PORT FORWARDING

- Overload/masquerade **no** permite conexiones desde afuera hacia adentro.
- Solo deja entrar tráfico de conexiones iniciadas desde adentro.
- **Port forwarding** permite publicar un servicio interno.
- Se implementa con NAPT y un mapeo **reverso estático** de puertos.
- Se configura a mano.

## TRAMPAS

- NAT **no** es un firewall; la seguridad la da el filtrado.
- NAPT no es lo mismo que NAT básico: agrega puertos.
- Sin port forwarding, desde Internet no se llega a un servicio interno.
- NAT traduce direcciones, no nombres.
- La tabla de traducciones es estado: si se pierde, se cortan las sesiones.
