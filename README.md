# 🎄🔍 Operación Pandas — El robo del diamante de Navidad

Píldora formativa de limpieza de datos con Python y Pandas —valores nulos,
duplicados, `dropna`, `fillna`, `assign` y un pipeline ETL básico— resolviendo
un robo en la gala de Navidad de un museo.

> Página de la píldora: https://wirp13.github.io/operacion-pandas-navidad/
> Repositorio: https://github.com/wirp13/operacion-pandas-navidad

## El caso

La noche del **22 de diciembre**, durante la gala de Navidad del Museo de la
Ciudad, el diamante de cinco millones de euros se exhibía en su vitrina
junto al gran árbol de la **Sala Diamante**, entre villancicos y luces.
Entre las **21:40 y las 22:00** las cámaras dejaron de grabar —las luces
del árbol parpadearon y el coro se quedó a media estrofa— y, cuando la
imagen volvió, la vitrina estaba vacía, sin un solo cristal roto: quien
entró usó una tarjeta válida y abrió la vitrina sin forzarla.

La policía os entrega tres archivos sucios: **27 sospechosos**, **41 registros
de acceso** y **10 evidencias**, con nulos, duplicados y registros sin
identificar. Algunos lectores de tarjetas fallaron esa noche. Vuestra misión,
en equipos de detectives, es limpiar los datos con criterio y cruzar las
evidencias: cada misión es una ventanita del calendario de adviento.

## Abrir en Google Colab

Los notebooks crean los CSV en la primera celda si no los encuentran, así que
funcionan sin subir archivos.

- Academia de detectives (entrenamiento guiado): [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/wirp13/operacion-pandas-navidad/blob/main/entrenamiento.ipynb)
- El expediente confidencial (investigación por equipos): [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/wirp13/operacion-pandas-navidad/blob/main/investigacion.ipynb)

Si el botón aún no funciona, descarga el `.ipynb`, entra en
[Google Colab](https://colab.research.google.com/), `Archivo → Subir cuaderno`,
elige el archivo y ejecuta celda a celda.

**Jupyter / VS Code en tu ordenador:**

```bash
pip install -r requirements.txt
jupyter notebook
```

Abre primero `entrenamiento.ipynb` y después `investigacion.ipynb`,
manteniendo los CSV en la misma carpeta que los notebooks.

## Estructura

| Archivo | Para qué sirve |
|---|---|
| `entrenamiento.ipynb` | Academia de detectives: teoría guiada con ejemplos ejecutados |
| `entrenamiento.csv` | Datos de práctica (10 registros, 5 nulos) |
| `investigacion.ipynb` | Escape room: las 6 misiones del caso, para completar en equipo |
| `sospechosos.csv` | 27 filas de sospechosos (con nulos y un duplicado) |
| `registros_acceso.csv` | 41 registros de acceso con tarjetas |
| `evidencias.csv` | 10 evidencias del caso |
| `expediente_policial.md` | Expediente del caso: historia, reglas y misiones |
| `index.html` | Página de la píldora (GitHub Pages) |
| `requirements.txt` | Dependencias |

## Reglas de oro de la investigación

- **El original, intacto:** los datos originales no se modifican; trabaja
  siempre sobre copias.
- **No inventar datos:** un valor nulo no es una prueba de nada, y nunca se
  inventan coartadas, declaraciones, identificadores ni evidencias.
- **La imputación no crea pruebas:** lo rellenado con `fillna` sirve para
  describir, nunca para acusar a nadie.
- **Lo que descartes, sepáralo:** puede contener información relevante; no lo
  destruyas.

> «Una investigación es tan fiable como los datos en los que se basa».

*Todos los datos, personas y hechos de este caso son ficticios, creados con
fines formativos. Ningún reno resultó sospechoso en el proceso.* 🦌
