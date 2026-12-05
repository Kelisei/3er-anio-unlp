# 13 — IPv4 Y DIRECCIONAMIENTO

## IDEA CENTRAL

Una dirección IPv4 es un número de **32 bits** que identifica una **interfaz**. Tiene una parte de **red** y una parte de **host**. Es lógica: cambia si el host cambia de red.

## 13.1 DIRECCIONAMIENTO IP

- Identifica unívocamente un **punto de acceso** (interfaz) a la red.
- Identifica primero la **red** y después el **host** dentro de ella.
- Un router o un host **multihome** tienen varias IPs, una por interfaz.
- Puede ser **global** (asignada por IANA) o **privada** (local).

## 13.2 FORMATO

- **32 bits**.
- Notación decimal con puntos, byte a byte: `192.168.1.10`.
- `2^32` direcciones teóricas; la organización jerárquica reduce las utilizables.
- Se mapean a nombres de dominio con **DNS**.
- Son direcciones **lógicas**, no físicas.

## 13.3 ESTRUCTURA

```
[ bits de red (netid) ][ bits de host (hostid) ]
```

- **Netid:** identifica la red.
- **Hostid:** identifica el host dentro de esa red.
- Los routers conectan redes.

## 13.4 CLASES HISTÓRICAS

Antes de 1981 no había clases: todas las redes eran de 8 bits. Después se definieron:

| Clase | Para qué | Tamaño |
|---|---|---|
| **A** | Pocas redes, muy grandes | /8 |
| **B** | Más redes, medianas | /16 |
| **C** | Muchas redes, chicas | /24 |
| **D** | Multicast | — |
| **E** | Experimental | — |

Con las clases apareció el problema del desperdicio; después se agregó **subnetting** y la **máscara**.

## 13.5 TIPOS DE DIRECCIONES

| Tipo | Destino |
|---|---|
| **Unicast** | Un host/interfaz específico. Las más comunes. |
| **Broadcast** | Todos los hosts de una red. |
| **Multicast** | Un grupo de hosts (clase D). |
| **Anycast** | El primero que responda. En IPv4 no tiene casos especiales. |

## TRAMPAS

- La IP identifica una **interfaz**, no una máquina completa.
- Un router tiene **varias** IPs.
- Clase A/B/C es histórica; hoy se usa **prefijo/CIDR**.
- Broadcast y multicast no son lo mismo: broadcast es toda la red; multicast, un grupo.
