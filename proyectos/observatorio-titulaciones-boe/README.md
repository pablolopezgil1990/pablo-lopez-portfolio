# Observatorio de titulaciones universitarias · Informe interactivo (BOE / RUCT)

Informe interactivo: relato visual guiado y zona de exploración sobre los títulos universitarios oficiales nuevos en España.

## Abrir

Se sirve como página estática. En local, levanta un servidor en esta carpeta (por ejemplo `python -m http.server`) y abre `index.html`: los datos se cargan con `fetch` y no funcionan abriendo el archivo directamente.

## Qué muestra

- **Portada**: los 4.521 títulos nuevos, cada uno como una línea en orden de publicación en el BOE.
- **Relato**: seis pasos sobre nivel, evolución, títulos conjuntos, ámbito ISCED y titularidad de las universidades.
- **Explora los datos**: filtros por periodo, nivel, naturaleza y clasificación; títulos por curso, mapa temático por ámbito, ranking de universidades y listado con buscador.

## Fuentes y alcance

- Títulos oficiales nuevos publicados en el BOE desde septiembre de 2016, enlazados con el Registro de Universidades, Centros y Títulos (RUCT).
- Ámbito de estudio según la clasificación ISCED (CNED-F).
- Una *participación* es una universidad en un título: los títulos conjuntos cuentan una vez por universidad.

## Datos

- `titulos.csv.gz`: un registro por título.
- `participaciones.csv.gz`: un registro por universidad y título.

El código de procesamiento no se publica.
