# 02 — DÓNDE SE IMPLEMENTA

## IDEA CENTRAL

La capa de enlace vive casi toda en la **tarjeta de red (NIC)**, no en el kernel. El chip que hace el trabajo pesado es el **controlador de enlace**.

## 2.1 HARDWARE

- Se implementa en un **adaptador de red** o **NIC** (Network Interface Card).
- El corazón es el **controlador de la capa de enlace**: un chip dedicado a entramar, detectar errores y transmitir.
- El adaptador se conecta al **bus del host** y el sistema lo trata como un dispositivo de E/S más.

## 2.2 SOFTWARE

Aunque la mayor parte está en hardware, el software se encarga de:

- Recibir datagramas desde la capa de red.
- Atender **interrupciones** del controlador cuando llega una trama.
- Entregar la trama a la capa superior.

## 2.3 ADAPTADORES SEMIAUTÓNOMOS

Los adaptadores de emisión y recepción son unidades **semiautónomas**: transfieren tramas sin que la CPU intervenga en cada byte.

Algunos controladores también hacen tareas de capa de red o transporte, por ejemplo **checksum en hardware**. Eso mejora la velocidad, pero **rompe la división por capas**; es un tema polémico en el diseño de redes.

## TRAMPAS

- La capa de enlace **no es solo software**: el hardware hace la mayor parte.
- Checksum en hardware no significa que la capa de enlace sea confiable.
- El adaptador no decide rutas: solo mueve tramas.
