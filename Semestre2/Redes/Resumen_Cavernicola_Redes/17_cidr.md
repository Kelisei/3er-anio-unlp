# 17 — CIDR Y SUPERNETTING

## IDEA CENTRAL

CIDR elimina las clases y permite usar **cualquier longitud de prefijo**. Sirve para asignar direcciones con precisión y **agrupar rutas** para que las tablas no exploten.

## 17.1 POR QUÉ APARECIÓ

Problemas del esquema con clases:

- Clases A y B: ~50% asignadas; clase C: solo ~2%.
- Las clases C eran `2^21` redes: las tablas de ruteo crecían muchísimo.
- Entre 1988 y 2000 las tablas de ruteo no paraban de crecer.

## 17.2 QUÉ ES

**Classless Inter-Domain Routing:**

- Elimina las clases.
- Usa **notación de prefijo**: `/24`.
- Permite máscaras de longitud variable (**VLSM**).
- Permite **resumen de rutas** (supernetting) para achicar tablas.

## 17.3 SUPERNETTING

Agrupar varias redes contiguas en un prefijo más corto.

Ejemplo: cuatro redes `/24` contiguas pueden resumirse en una `/22` si comparten los bits altos.

```
192.168.0.0/24
192.168.1.0/24
192.168.2.0/24
192.168.3.0/24
        ↓
192.168.0.0/22
```

El router anuncia una sola ruta en vez de cuatro.

## 17.4 VENTAJAS

- Asignación más eficiente del espacio.
- Tablas de ruteo más chicas.
- Menos procesamiento en los routers.
- Base para **longest prefix match**.

## TRAMPAS

- CIDR **no** crea direcciones: administra mejor las que hay.
- Resumir rutas solo funciona si las redes son **contiguas** y comparten prefijo.
- `/22` es más corto que `/24`, pero abarca **más** direcciones.
- CIDR y VLSM se complementan, no son lo mismo: CIDR es el esquema sin clases; VLSM, el uso de máscaras variables dentro de una red.
