# 15 — DIRECCIONAMIENTO FIJO

## IDEA CENTRAL

El direccionamiento fijo asigna a cada dispositivo una IP **permanente**. Es simple, pero desperdicia direcciones y no escala.

## 15.1 QUÉ ES

- La IP se configura manualmente y no cambia al reconectarse.
- Se opone a la IP **dinámica**, que asigna DHCP.
- Es “por clase”: se usan los hosts que permite la clase.

## 15.2 PROBLEMAS

1. **Desperdicio:** los prefijos fijos por clase no se ajustan al tamaño real de cada red.
2. **Escasez:** muchas direcciones quedan reservadas y sin usar.
3. **Crecimiento:** Internet creció más rápido de lo que el esquema soportaba; las tablas de ruteo del núcleo se hicieron enormes.
4. **Movilidad:** si un host cambia de red, cambia su IP. IPv4 lo ataca; IPv6 lo resuelve mejor.

## 15.3 SOLUCIONES EN IPv4

- **Subnetting:** dividir una red en subredes.
- **CIDR:** eliminar las clases y usar prefijos.
- **NAT:** traducir direcciones privadas a públicas.
- **DHCP:** asignar direcciones automáticamente.

Todo esto queda **definitivamente resuelto en IPv6**, que tiene direcciones de sobra y autoconfiguración.

## TRAMPAS

- Fijo no significa “más seguro”; significa “configurado a mano”.
- Subnetting y CIDR no agrandan el espacio de 32 bits: lo administran mejor.
- NAT no resuelve la escasez de fondo; la palia.
