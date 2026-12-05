# 05 — LAN (REDES DE ÁREA LOCAL)

## IDEA CENTRAL

Una **LAN** conecta computadoras dentro de un área geográfica limitada (un edificio, un campus). Los protocolos de acceso múltiple son los que hacen que esa convivencia funcione.

## 5.1 CARACTERÍSTICAS

- Cobertura chica y controlada.
- Conexiones rápidas y baratas.
- Muy comunes en universidades y empresas.
- Comparten el medio o usan switches.

## 5.2 DOS TECNOLOGÍAS HISTÓRICAS

En los años 80 competían:

1. **Ethernet** — acceso aleatorio (CSMA/CD).
2. **Token Ring y FDDI** — paso de testigo.

### Token Ring

- Los nodos están conectados en un **anillo**.
- Un **testigo** circula en orden predefinido.
- Solo transmite el que tiene el testigo.
- La trama recorre el anillo; el destino la lee al pasar.
- El **emisor** elimina la trama cuando vuelve, para no congestionar.

### FDDI

- Pensada para LAN más grandes.
- En Token Ring, que la trama recorra todo el anillo y vuelva es ineficiente.
- FDDI hace que el **destino** elimine la trama.

## 5.3 POR QUÉ GANÓ ETHERNET

- Se consolidó temprano.
- Más barata y simple que Token Ring, FDDI y ATM.
- Velocidad igual o mejor.
- Hardware accesible, incluso para redes domésticas.

## TRAMPAS

- Token Ring **no** es Ethernet con otro cable: cambia el mecanismo de acceso.
- En Token Ring el emisor elimina la trama; en FDDI, el destino.
- LAN no es sinónimo de Ethernet, aunque hoy casi lo sea.
