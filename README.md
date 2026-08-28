# 🎬 Netflix Dashboard | Análisis de títulos publicados

![Netflix Dashboard](./images/netflix-dashboard.png)

## 📊 Descripción del proyecto

Este proyecto presenta un **dashboard interactivo de Netflix** desarrollado con el objetivo de analizar la distribución y evolución de los títulos publicados en la plataforma.

El tablero permite explorar información relacionada con:

- 📅 Evolución de títulos publicados por año.
- 🎭 Distribución de títulos por género/categoría.
- 🎬 Comparación entre películas y series.
- 🌎 Distribución de títulos por país.
- 🇦🇷 Identificación y análisis de producciones argentinas.
- 🔎 Filtrado de información mediante un rango de años.

El proyecto busca transformar datos de títulos de Netflix en información visual y fácil de interpretar, facilitando la identificación de tendencias y patrones dentro del catálogo.

---

## 🎯 Objetivos

Los principales objetivos del dashboard son:

1. Analizar cómo evolucionó la cantidad de títulos publicados a lo largo de los años.
2. Identificar las categorías con mayor cantidad de títulos.
3. Comparar la cantidad de películas frente a series.
4. Analizar qué países concentran una mayor cantidad de producciones.
5. Identificar la cantidad de producciones argentinas dentro del catálogo.
6. Facilitar la exploración de los datos mediante filtros interactivos.

---

## 📌 Principales KPIs

El dashboard presenta diferentes indicadores generales:

| KPI | Valor |
|---|---:|
| 🎬 Títulos publicados | **8.807** |
| 🇦🇷 Producciones argentinas | **56** |
| 🌎 País con mayor producción | **United States** |
| 📅 Período analizado | **2008 - 2021** |

> Los valores pueden cambiar dependiendo de los filtros aplicados al dashboard.

---

## 📈 Visualizaciones

### 1. Títulos publicados por año

Permite observar la evolución de la cantidad de títulos publicados durante el período analizado.

Se puede observar un crecimiento significativo del catálogo a partir de los últimos años del período, alcanzando su máximo alrededor de **2019**.

---

### 2. Títulos publicados por tipo

Se analiza la composición del catálogo entre:

- 🎥 Movies
- 📺 Series

En el conjunto analizado predominan las **películas**, representando aproximadamente el **69,62%** de los títulos, mientras que las series representan aproximadamente el **30,38%**.

---

### 3. Títulos publicados por género

El dashboard permite identificar las categorías con mayor presencia dentro del catálogo.

Las principales categorías visualizadas son:

| Categoría | Títulos publicados |
|---|---:|
| Dramas | 1.600 |
| Comedies | 1.210 |
| Action & Adventure | 859 |
| Documentaries | 829 |
| International TV Shows | 774 |
| Children & Family Movies | 605 |
| Crime TV Shows | 399 |
| Kids' TV | 388 |
| Stand-Up Comedy | 334 |

La categoría con mayor cantidad de títulos es **Dramas**.

---

### 4. Títulos publicados por país

Esta visualización permite identificar los países con mayor cantidad de títulos dentro del catálogo.

Entre los principales países se encuentran:

- 🇺🇸 United States
- 🇮🇳 India
- 🇬🇧 United Kingdom
- 🇯🇵 Japan
- 🇰🇷 South Korea

Estados Unidos aparece como el país con mayor cantidad de títulos dentro del análisis.

---

### 5. Producciones argentinas 🇦🇷

El dashboard incorpora una sección específica para analizar los títulos identificados como **producción argentina**.

Actualmente se contabilizan **56 títulos** asociados a Argentina dentro del conjunto analizado.

Además, se incluye un listado detallado con información como:

- `show_id`
- `title`
- `duration`
- `categoria`
- `Produccion Argentina`

Esto permite pasar de una visión general a un nivel de detalle sobre cada producción.

---

## 🔎 Filtros interactivos

El dashboard cuenta con un filtro de **rango de años**, permitiendo seleccionar el período de análisis.

Esto hace posible responder preguntas como:

- ¿Cuántos títulos se publicaron en un determinado período?
- ¿Cómo cambió la composición del catálogo?
- ¿Qué categorías tuvieron mayor presencia?
- ¿Cómo evolucionó la producción argentina?
- ¿Qué tipo de contenido predominó?

---

## 💡 Principales insights

A partir del análisis realizado se pueden destacar algunos hallazgos:

- 📈 El catálogo presenta un crecimiento importante durante los últimos años del período analizado.
- 🎥 Las películas representan la mayor parte del catálogo frente a las series.
- 🎭 **Dramas** es la categoría con mayor cantidad de títulos.
- 🌎 **Estados Unidos** es el principal país asociado a los títulos analizados.
- 🇦🇷 Se identifican **56 producciones argentinas**.
- 📅 El año **2019** presenta el mayor volumen de publicaciones dentro del período analizado.

---

## 🛠️ Herramientas utilizadas

Este proyecto fue desarrollado utilizando herramientas de análisis y visualización de datos.

### Visualización
- **Power BI**
- Data visualization
- Interactive dashboards
- KPI Cards
- Charts
- Tables
- Filters / Slicers

### Datos
- Dataset de títulos de Netflix.
- Procesamiento y transformación de datos.
- Clasificación por tipo, categoría, país y año.
