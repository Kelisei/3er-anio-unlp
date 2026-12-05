# 19 — RUTEO

## IDEA CENTRAL

Rutear es **decidir el camino** y llenar la tabla; reenviar es **mover** cada paquete según esa tabla. La tabla guarda red destino, próximo salto e interfaz de salida.

## 19.1 TABLA DE RUTEO

| Campo | Qué indica |
|---|---|
| **Red destino / máscara** | A qué red va. |
| **Next hop** | IP del próximo salto. |
| **Interfaz de salida** | Por dónde sale. |
| **Métrica** | Costo de la ruta (saltos, ancho de banda…). |

Casos especiales:

- `0.0.0.0/0` → **ruta por defecto**; se usa si nada más coincide.
- Gateway `0.0.0.0` → red **directamente conectada**.

En Linux también aparecen:

- **Destination**: red destino.
- **Gateway**: próximo salto.
- **Genmask**: máscara.
- **Metric**: prioridad/costo.
- **Iface**: interfaz.

## 19.2 HOST, ROUTER Y MULTIHOME

| Nodo | Interfaces | ¿Reenvía? | Participa del ruteo |
|---|---|---|---|
| Host | Una | No | Pasivamente |
| Router | Varias | Sí | Activamente |
| Multihome | Varias | No | No |

- El **host** solo despacha sus propios mensajes.
- El **router** despacha desde cualquier interfaz y propaga información.
- El **multihome** tiene varias interfaces, pero no rutea.

## 19.3 RIB Y FIB

- **RIB (Routing Information Base):** tabla de ruteo construida por los protocolos.
- **FIB (Forwarding Information Base):** versión optimizada que usa el plano de datos para reenviar rápido.
- El router **rutea** con la RIB y **reenvía** con la FIB.

## 19.4 RUTEO ESTÁTICO vs DINÁMICO

| | Estático | Dinámico |
|---|---|---|
| Configuración | Manual | Protocolos + configuración inicial |
| Adaptación | No | Automática |
| Escalabilidad | Baja | Alta |
| Recursos | Pocos | Más CPU/memoria |
| Control | Alto | Menor |
| Tolerancia a fallos | Baja | Alta |

## 19.5 PROTOCOLOS DE ENRUTAMIENTO

### Por ámbito

| Tipo | Alcance | Ejemplos |
|---|---|---|
| **IGP** | Dentro de un AS | OSPF, EIGRP, RIP |
| **EGP** | Entre AS | BGP |

### Por método

| Método | Idea | Ejemplo |
|---|---|---|
| **Vector de distancia (DV)** | Ruta según distancia al destino | RIP |
| **Estado de enlace (LS)** | Cada router ve la topología completa | OSPF |
| **Vector de camino (PV)** | Como DV, pero guarda el camino | BGP |
| **Híbrido** | Mezcla DV y LS | EIGRP |

## 19.6 DOMINIOS Y AS

- **Routing Domain:** routers que comparten el mismo protocolo de ruteo. Un AS puede tener varios.
- **Sistema Autónomo (AS):** redes bajo una misma administración y política. Tiene un número único, **ASN**.

## 19.7 TAREAS DE UN ROUTER

Cuando llega un paquete:

1. Validar la cabecera IP.
2. Calcular el checksum de cabecera.
3. Leer la IP destino.
4. Buscar en la tabla y elegir el **prefijo más largo** (*longest prefix match*).
5. Decrementar el **TTL**.
6. Fragmentar si hace falta.
7. Reenviar o descartar.
8. Generar **ICMP** si corresponde.

## TRAMPAS

- La tabla no guarda el camino completo: solo el **próximo salto**.
- **Longest prefix match** gana siempre, aunque otra ruta tenga mejor métrica.
- TTL se decrementa **antes** de reenviar.
- Un host puede tener tabla de ruteo, pero no reenvía paquetes de otros.
- RIP es vector de distancia; OSPF es estado de enlace; BGP es vector de camino.
