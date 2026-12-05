# 09 — CONMUTADORES (SWITCHES)

## IDEA CENTRAL

El switch es un dispositivo de **capa de enlace** que aprende MACs y reenvía cada trama **solo por el puerto correcto**. Reemplazó al hub y eliminó las colisiones.

## 9.1 FUNCIONAMIENTO

- Topología en **estrella** con switch central.
- Es **transparente**: los nodos no configuran rutas.
- Es **inteligente**: mira la MAC destino y elige el puerto.
- Tiene **buffers** de salida: si llega más rápido de lo que sale, almacena.
- Cada enlace es un **dominio de colisión** independiente.
- Es **plug & play** y **autoaprendizaje**.

## 9.2 TABLA DEL SWITCH

Contiene:

- MAC del emisor.
- Interfaz de donde vino.
- Momento en que se aprendió.

### Reenvío y filtrado

Llega una trama desde la interfaz X hacia `DD-DD-DD-DD-DD-DD`:

| Situación | Acción |
|---|---|
| No hay entrada para DD | Reenvía a todas menos X (**flooding**). |
| DD está en X | Descarta. |
| DD está en otra interfaz | Reenvía por esa interfaz. |

### Autoaprendizaje

1. Tabla vacía al arrancar.
2. Por cada trama entrante, guarda MAC origen, interfaz y hora.
3. Borra entradas vencidas por **TTL**.

## 9.3 MÉTODOS DE CONMUTACIÓN

| Método | Qué lee | Velocidad | Seguridad |
|---|---|---|---|
| **Store and forward** | Trama completa + CRC | Más lento | Alta |
| **Fragment free** | Primeros 64 bytes | Media | Media |
| **Cut-through** | Hasta MAC destino | Muy rápido | Baja |

## 9.4 PROPIEDADES

1. **Eliminación de colisiones:** cada puerto es su dominio; la tasa agregada es la suma de las interfaces.
2. **Enlaces heterogéneos:** mezcla 10BASE-T, 100BASE-FX, 1000BASE-T, etc.
3. **Administración:** seguridad, gestión remota, desconexión automática de un adaptador defectuoso, stats de tráfico y colisiones. Un cable cortado afecta solo a ese nodo.

## 9.5 SWITCH vs ROUTER

| | Switch | Router |
|---|---|---|
| Capa | Enlace | Red |
| Tabla | MAC | Ruteo |
| Reenvío | Por MAC | Por IP |
| Configuración | Plug & play | Manual |
| Ciclos | Puede tenerlos (STP) | Direccionamiento jerárquico |

**Pros del switch:** plug & play, altas tasas de filtrado/reenvío.
**Contras:** ciclos → STP; tablas ARP grandes y tráfico ARP en redes grandes; no protege contra tormentas de broadcast.

**Pros del router:** direccionamiento jerárquico, sin ciclos, cortafuegos contra broadcast.
**Contras:** no es plug & play; hay que configurar IPs.

## 9.6 VLAN

**Problema sin VLAN:**

1. Tráfico ARP/DHCP se propaga por toda la red.
2. Un switch por segmento desperdicia hardware.
3. Mover una PC de grupo obliga a cambiar cables.

**Solución:** un switch compatible con VLAN crea varias redes virtuales sobre la misma infraestructura. El administrador asigna puertos a VLANs.

- **Comunicación entre VLANs:** router externo o switch capa 3.
- **VLAN trunking:** un puerto troncal transporta todas las VLANs entre switches.
- **Etiqueta 802.1Q:** 4 bytes (TPID de 2 bytes + TCI de 2 bytes) para saber de qué VLAN viene la trama.
- Las VLAN pueden basarse en **puertos** o en **direcciones**.

## 9.7 EXTRA

- **Hubs pasivos:** repiten la señal.
- **Hubs activos:** regeneran la señal, más alcance.
- **Hubs inteligentes:** administración y diagnóstico.
- Los hubs detectan colisiones y generan **jam**.
- **Bridge:** une dos segmentos o adapta protocolos de enlace; un switch es un bridge multipuerto.
- Administración por consola, web, SSH o Telnet; documentar configuración y respaldar firmware.

## TRAMPAS

- El switch separa **colisiones**, no broadcast (salvo VLAN).
- **Flooding** no es lo mismo que broadcast: es reenviar por no conocer la MAC.
- Store-and-forward es más seguro porque verifica CRC.
- Un ciclo de switches necesita **STP**; si no, la trama circula infinito.
- Un router no es plug & play.
