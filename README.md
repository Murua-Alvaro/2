# Mapa electoral por sección — Mazatlán 2024

Esta carpeta está lista para subirse a un repositorio de GitHub Pages.

## Archivos incluidos

- `index.html`: sitio interactivo con Leaflet.
- `electoral_mazatlan_2024.json`: datos electorales por sección, en formato cruzable por `seccion`.
- `electoral_mazatlan_2024.csv`: versión limpia del CSV original, con nombres de columnas normalizados.

## Archivo que debe estar en el repositorio

Para que el mapa pinte los polígonos seccionales, conserva o sube el GeoJSON del mapa anterior con este nombre exacto:

`mazatlan_secciones_5pct_wgs84.geojson`

El archivo debe estar en la raíz del repositorio, junto al `index.html`.

La unión se hace así:

- GeoJSON: `feature.properties.seccion`
- Datos electorales: `electoral_mazatlan_2024.json` → `secciones["<seccion>"]`

## Resumen del CSV procesado

- Municipio: Mazatlán
- Año: 2024
- Secciones electorales en la base: 523
- Lista nominal total: 400,183
- Votos totales registrados: 207,329
- Participación ponderada: 51.81%

## Lecturas disponibles en el mapa

El selector `Color del mapa` permite ver:

1. Ganador por bloque.
2. Fuerza vs. No Fuerza.
3. Partido ganador individual.
4. Participación electoral.
5. Margen de victoria.
6. Competitividad.

## Cómo subirlo a GitHub Pages

1. Entra a tu repositorio.
2. Sube `index.html`, `electoral_mazatlan_2024.json` y `electoral_mazatlan_2024.csv`.
3. Verifica que también esté `mazatlan_secciones_5pct_wgs84.geojson`.
4. Entra a `Settings` → `Pages`.
5. En `Build and deployment`, selecciona:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/root`
6. Guarda y abre la URL que te da GitHub Pages.

## Nota técnica

El sitio no requiere servidor propio. Funciona como página estática. GitHub Pages puede cargar los archivos JSON y GeoJSON porque quedan en el mismo dominio del repositorio.
