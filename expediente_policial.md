# 🎄 Expediente policial — Operación Pandas: el robo del diamante de Navidad

**Caso:** desaparición del diamante del Museo de la Ciudad
**Fecha:** noche del 22 de diciembre, gala de Navidad del museo
**Ventana del robo:** 21:40–22:00 (cámaras sin grabar)
**Estado:** abierto. Se busca equipo de detectives de datos.

---

## 1. Los hechos

Era la noche grande del museo: gala de Navidad, villancicos en el vestíbulo y
el diamante de cinco millones de euros exhibido en su vitrina junto al
gran árbol de la **Sala Diamante**, brillando más que la estrella que
coronaba el árbol.

A las **21:40** las luces del árbol parpadearon, el coro se quedó a media
estrofa y las cámaras de seguridad dejaron de grabar. Veinte minutos después,
a las **22:00**, la imagen volvió… y el diamante ya no estaba en su vitrina.

Datos confirmados por la primera inspección:

- No hay cristales rotos ni signos de entrada forzada: quien entró usó una
  **tarjeta válida**.
- El sensor de peso de la vitrina registró la retirada del diamante durante
  el apagón de cámaras.
- El cuadro eléctrico muestra marcas recientes de herramienta.
- Varios lectores de tarjetas fallaron durante la noche, según el informe
  técnico de recepción.

## 2. El material entregado

La policía os entrega tres archivos, y están sucios de verdad:

| Archivo | Contenido |
|---|---|
| `sospechosos.csv` | 27 filas: personal, empresas externas y visitantes, con nulos y un duplicado |
| `registros_acceso.csv` | 41 registros de tarjetas: entradas, salidas y algún misterio |
| `evidencias.csv` | 10 evidencias recogidas en la escena |

Antes de tocar el caso, todo detective pasa por la **Academia**
(`entrenamiento.ipynb`), con un expediente de práctica de 10 registros.

## 3. Reglas de la investigación

1. **El original, intacto.** Los datos originales nunca se modifican: se
   trabaja sobre copias y cada transformación queda registrada en código.
2. **Primero diagnosticar, después limpiar.** Sin contar nulos y duplicados
   no se puede demostrar que la limpieza ha funcionado.
3. **No inventar datos.** Un hueco es ausencia de información, no una prueba.
   Nunca se inventan coartadas, declaraciones, identificadores ni evidencias.
4. **La imputación no crea pruebas.** Rellenar con la mediana o con
   «Desconocido» sirve para describir el conjunto, jamás para acusar a una
   persona.
5. **Lo descartado se separa, no se destruye.** Un registro sin identificar
   puede ser un fallo del lector… o una pista. Se aparta y se razona.

## 4. Las misiones: calendario de adviento del detective

Seis ventanitas, en equipos de 2-3. Nombres de equipo navideños bienvenidos:
*Los renos de datos*, *Escuadrón Turrón*, *Pandas con bufanda*…

| Ventanita | Misión | Tiempo orientativo |
|---|---|---|
| 🎁 1 | El expediente contaminado: diagnóstico de los tres archivos | 3 min |
| 🎁 2 | El sospechoso duplicado: duplicados exactos sin borrar movimientos legítimos | 2 min |
| 🎁 3 | Identidades desconocidas: separar sin identificar, sin destruir | 3 min |
| 🎁 4 | Las piezas que faltan: `fillna` con criterio y etiquetas honestas | 3 min |
| 🎁 5 | El protocolo forense: pipeline ETL reproducible y validación | 4 min |
| 🎁 6 | La acusación final: cruzar evidencias con los datos limpios | 3 min |

El detalle de cada misión, con pistas, está en `investigacion.ipynb`.

## 5. Pregunta trampa para calentar

Un registro sin nombre ni identificador… ¿es el sospechoso principal o un
fallo del lector de tarjetas? Guardad vuestra respuesta para el final: en
Navidad, como en los datos, no todo lo que brilla —ni todo lo que falta— es
lo que parece.

> «Una investigación es tan fiable como los datos en los que se basa».

*Todos los datos, personas y hechos son ficticios, creados con fines
formativos.*
