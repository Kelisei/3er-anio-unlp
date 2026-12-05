# Redes · Resumen Cavernícola

Resumen propio de **Redes y Comunicaciones (SI304)**, armado a partir del material de la materia. Enfoque: capa de enlace y capa de red, que es donde se concentran los parciales.

## Capa de enlace

**Idea central:** llevar una **trama** de un nodo al nodo vecino por un enlace. No es extremo a extremo: es salto a salto.

### Servicios

- **Entramado**: encapsula el datagrama de red en una trama (cabecera + datos + cola).
- **Acceso al enlace**: reglas MAC para decidir quién transmite.
- **Entrega fiable**: solo en enlaces con errores; usa ACK y retransmisión.
- **Control de flujo**: evita desbordar el buffer del receptor.
- **Detección/corrección de errores**: bits extra (EDC) para detectar o corregir.
- **Half/full duplex**: transmitir en ambos sentidos, no necesariamente a la vez.

Se implementa en la **NIC** (tarjeta de red); el núcleo es el controlador de enlace. Parte del software maneja interrupciones y entrega de tramas.

### Detección de errores

| Técnica | Idea | Limitación |
|---|---|---|
| Paridad simple | Agrega 1 bit para que la cantidad de 1 sea par/impar | No detecta errores pares |
| Paridad bidimensional | Paridad por filas y columnas | Detecta y a veces corrige; no todo |
| Checksum | Suma con complemento a 1 | Más débil que CRC |
| **CRC** | División por un generador acordado; se envía el resto | Muy fuerte; estándar en enlace |

**CRC:** emisor y receptor acuerdan un generador; el emisor calcula el resto de dividir los datos por el generador y lo adjunta. El receptor repite la división: si el resto es cero, no detectó error.

### Acceso múltiple (MAC)

| Familia | Cómo | Ejemplos |
|---|---|---|
| Particionamiento de canal | Divide el canal en porciones | TDMA, FDMA, CDMA |
| Acceso aleatorio | Todos pueden transmitir; si chocan, reintentan | ALOHA, CSMA, CSMA/CD |
| Toma de turnos | Se turnan ordenadamente | Polling, token passing |

- **ALOHA**: transmite sin escuchar; si colisiona, reintenta. Eficiencia baja.
- **CSMA**: escucha antes de transmitir (“carrier sense”).
- **CSMA/CD**: además detecta la colisión mientras transmite, aborta y reintenta. Es el de Ethernet clásico.
- **Backoff exponencial binario**: tras una colisión, espera un tiempo aleatorio que crece con la cantidad de intentos.

### Direccionamiento y ARP

- **MAC**: 48 bits, grabada en la NIC. Identifica la interfaz a nivel de enlace.
- **ARP**: dado un IP de la misma subred, pregunta “¿quién tiene este IP?” por broadcast y guarda la respuesta en la tabla ARP.
- Para salir de la subred, el host envía la trama a la MAC del **router** (gateway), no a la del destino final.

### Ethernet

- Trama: preámbulo, MAC destino, MAC origen, tipo, datos, CRC.
- MTU típica: 1500 bytes; trama mínima: 64 bytes (si no, se rellena).
- Servicio **sin conexión y no fiable**: no hay ACK de enlace; si se pierde, se recupera en transporte.
- **Switch**: aprende MACs, reenvía solo al puerto correcto, filtra y separa dominios de colisión.
- **VLAN**: divide lógicamente un switch en varias LAN; se etiqueta con 802.1Q.
- **STP**: evita bucles en topologías con switches redundantes.

### PPP y MPLS

- **PPP**: enlace punto a punto; entramado, byte stuffing, LCP para configurar el enlace y NCP para protocolos de red.
- **MPLS**: conmuta por etiquetas; no es una capa nueva, se suele ubicar entre enlace y red.

## Capa de red

**Idea central:** llevar un **datagrama** de un host a otro, atravesando varias redes. Es **extremo a extremo**.

### Reenvío vs enrutamiento

| | Reenvío (forwarding) | Enrutamiento (routing) |
|---|---|---|
| Qué | Mover un paquete de una interfaz de entrada a una de salida | Calcular la ruta extremo a extremo |
| Plano | Datos | Control |
| Escala de tiempo | Muy corta | Larga |
| Implementación | Hardware | Software |

### IPv4

- **Sin conexión**, **best effort**, no confiable: no garantiza entrega, orden ni duplicados.
- **32 bits**, notación decimal con puntos.
- Clases históricas: A, B, C, D (multicast), E (experimental).
- **Privadas**: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.
- **Especiales**: loopback `127.0.0.0/8`, link-local `169.254.0.0/16`, broadcast de subred.
- **Máscara**: separa bits de red y de host. La dirección de red tiene todos los bits de host en 0; la de broadcast, en 1.

### Subnetting y CIDR

- **FLSM**: misma máscara para todas las subredes; se piden bits prestados a la parte de host.
- **VLSM**: máscaras distintas según la cantidad de hosts necesaria; más eficiente.
- **CIDR**: notación `/n`; permite supernetting (agrupar redes) y routing sin clases.
- **Longest prefix match**: el router elige la ruta más específica.

### Datagrama IPv4

Campos clave: versión, IHL, TOS, longitud total, identificación, flags, offset de fragmentación, **TTL**, protocolo, checksum de cabecera, IP origen y destino, opciones.

- **TTL**: se decrementa en cada router; si llega a 0, se descarta y se avisa con ICMP.
- **Fragmentación**: si el datagrama supera la MTU del enlace, se fragmenta; se reensambla en el destino.

### Ruteo

- **Tabla de ruteo**: destino, máscara, next hop, interfaz, métrica.
- **Estático**: lo configura el administrador.
- **Dinámico**: los routers intercambian información.
  - **RIP**: vector de distancia.
  - **OSPF**: estado de enlace.
  - **BGP**: vector de camino, entre sistemas autónomos.

### ICMP

Protocolo de control y errores, no de datos.

- **Echo request/reply**: ping.
- **Destino inalcanzable**.
- **TTL expirado** (lo usa traceroute).
- **Redirect**.
- **Source quench**: obsoleto.
- **Timestamp**, **address mask**: históricos.

### DHCP y NAT

- **DHCP**: asigna IP, máscara, gateway y DNS. Intercambio **DORA**: Discover, Offer, Request, Ack.
- **NAT**: traduce IP privadas a una IP pública.
- **NAPT**: además traduce puertos, permitiendo muchas sesiones con una IP.
- **Port forwarding**: redirige un puerto público a un host interno.

### IPv6

- **128 bits**, direcciones hexadecimales.
- **Unicast**, **multicast**, **anycast**; no hay broadcast.
- Cabecera simplificada; **no hay checksum de cabecera**.
- **SLAAC**: autoconfiguración sin DHCP.
- NAT deja de ser necesario por la abundancia de direcciones, aunque puede usarse por seguridad/compatibilidad.

## Trampas

- **MAC ≠ IP**: MAC es enlace/salto a salto; IP es red/extremo a extremo.
- **ARP** solo resuelve IP→MAC en la misma subred; para otra subred se usa la MAC del gateway.
- **Hub** repite a todos (un dominio de colisión); **switch** separa colisiones; **router** separa broadcast.
- **CSMA/CD** es half-duplex; en full-duplex no hay colisiones.
- **TTL** no es tiempo: es cantidad de saltos.
- Las **IP privadas** no se rutean por Internet.
- **Subnetting**: la dirección de red y la de broadcast no se asignan a hosts.
- **IPv6** no usa broadcast; usa multicast.
