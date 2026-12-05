# 07 — ARP (PROTOCOLO DE RESOLUCIÓN DE DIRECCIONES)

## IDEA CENTRAL

ARP traduce **IP → MAC** dentro de una subred. Si sé la IP pero no la MAC, pregunto por broadcast; el dueño responde con la suya.

## 7.1 TABLA ARP

Cada nodo mantiene una tabla:

| IP | MAC | TTL |
|---|---|---|
| 192.168.1.10 | AA-BB-CC-DD-EE-FF | … |

El **TTL** borra entradas viejas para que la tabla no quede obsoleta.

## 7.2 CONSULTA Y RESPUESTA

1. Quiero enviar a una IP de mi subred y no tengo su MAC.
2. Envío una **consulta ARP en broadcast**: “¿Quién tiene esta IP?”.
3. Todos los nodos comparan la IP consultada con la propia.
4. El dueño responde en **unicast** con su MAC.
5. Guardo la respuesta en la tabla.

ARP se construye y se limpia solo; no hay que configurarlo a mano.

## 7.3 ARP FUERA DE LA SUBRED

Si el destino está en otra subred, la trama **no** va a la MAC del destino final: va a la MAC del **router** (gateway).

### Ejemplo

- Host A: `111.111.111.111`, subred 1.
- Host B: `222.222.222.222`, subred 2.
- Router conecta ambas, con una IP en cada una.

**Proceso:**

1. A quiere mandar a B; como no es su subred, envía al router.
2. Si no conoce la MAC del router, la pide por **ARP**.
3. A arma la trama con **MAC destino = router** y **IP destino = B**.
4. El router recibe, consulta su tabla de reenvío y elige la interfaz de salida.
5. El router encapsula en una **nueva trama** con la MAC de la subred 2.
6. Si no conoce la MAC de B, usa **ARP** otra vez.
7. B recibe el datagrama.

**ARP se usa dos veces:** para la MAC del router y para la MAC del destino final.

## 7.4 HOSTS Y ROUTERS

| | Host | Router |
|---|---|---|
| IP | Una | Una por interfaz |
| Adaptador | Uno | Uno por interfaz |
| Tabla ARP | Una | Una por interfaz |
| Reenvía entre redes | No | Sí |

Un **host multihome** tiene varias interfaces, pero no rutea.

## TRAMPAS

- ARP solo resuelve **IP → MAC**; no al revés.
- Para otra subred, la MAC destino es la del **router**.
- La IP destino del datagrama **no** cambia; la MAC sí en cada salto.
- ARP está entre enlace y red; no encaja perfecto en una sola capa.
