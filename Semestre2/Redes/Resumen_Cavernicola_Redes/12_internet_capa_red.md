# 12 — INTERNET, CAPA DE RED Y FUNCIONES

## IDEA CENTRAL

La capa de red lleva **paquetes de un host a otro** atravesando varias redes. Tiene dos planos: **datos** (reenviar) y **control** (decidir rutas).

## 12.1 INTERNET

- Internet es un conjunto de redes interconectadas de forma **jerárquica**.
- La capa de red está presente en **todos** los protocolos de Internet.
- El modelo actual está dominado por HTTP y la concentración de tráfico.

## 12.2 CAPA DE RED

- Es una de las capas más complejas.
- Se divide en **plano de datos** y **plano de control**.
- Su PDU es el **paquete / datagrama IP** (no confundir con el datagrama de usuario UDP).
- El dispositivo principal es el **router**.
- Es **extremo a extremo**, pero debe estar implementada en **todos** los dispositivos intermedios.

## 12.3 FUNCIONES

### Reenvío (forwarding)

- Cuando un paquete llega a una interfaz de entrada, el router lo pasa a la interfaz de salida correcta.
- Es una acción **local**.
- Ocurre en escalas de tiempo **muy cortas**.
- Se implementa en **hardware** (plano de datos).
- Puede descartar, duplicar o enviar por varios enlaces.

### Enrutamiento (routing)

- Determina el **camino extremo a extremo**.
- Lo hacen los **algoritmos de enrutamiento**.
- Ocurre en escalas de tiempo **largas**.
- Se implementa en **software** (plano de control).

| | Forwarding | Routing |
|---|---|---|
| Qué | Mueve un paquete | Calcula la ruta |
| Plano | Datos | Control |
| Tiempo | Muy corto | Largo |
| Implementación | Hardware | Software |
| Alcance | Local | Extremo a extremo |

## 12.4 PROTOCOLOS IP ACTUALES

- **IPv4** e **IPv6**.
- **No** son versiones compatibles del mismo protocolo.
- Brindan servicio a transporte y usan servicios de enlace.

## 12.5 IPv4

- **No orientado a conexión.**
- **Best effort:** hace lo posible, pero no garantiza entrega, orden ni ausencia de duplicados.
- Funciones:
  - Direccionamiento.
  - Ruteo / forwarding / switching L3.
  - Multiplexación y demultiplexación de protocolos superiores.
  - Funciones accesorias: fragmentación, TTL, detección de errores.
- Es el núcleo de Internet y necesita **helpers**: ICMP e IGMP.

## TRAMPAS

- **Forwarding ≠ routing:** uno mueve, el otro decide.
- La capa de red está en **todos** los nodos, no solo en los extremos.
- IPv4 **no** garantiza entrega; eso es TCP, no IP.
- El datagrama IP no es el datagrama UDP.
