# Music Streaming User Behavior Analysis

> Análisis de hábitos de escucha musical comparando patrones de consumo entre dos ciudades

![Python](https://img.shields.io/badge/Python-3.9-blue)
![Pandas](https://img.shields.io/badge/Pandas-1.x-green)
![Status](https://img.shields.io/badge/Status-Completed-success)

##  Descripción

Análisis de datos reales de una plataforma de streaming musical para entender los **hábitos de escucha** de usuarios en dos ciudades: **Springfield** y **Shelbyville**. 

Este proyecto marca mi primera experiencia trabajando con **Pandas** y datasets del mundo real en formato CSV.

### Contexto
Como analista de datos, el objetivo es extraer información valiosa sobre:
- ¿Cómo varía la actividad musical según el día de la semana?
- ¿Existen diferencias en los hábitos de escucha entre ciudades?
- ¿Qué géneros son más populares en cada ubicación?
- ¿Cuáles son los horarios pico de reproducción?

##  Objetivos del proyecto

### Etapa 1: Descripción de datos
- Exploración inicial del dataset
- Identificación de estructura y tipos de datos
- Análisis de primeras observaciones

### Etapa 2: Preprocesamiento
- **Limpieza de nombres de columnas**
- **Manejo de valores duplicados**
- **Tratamiento de valores ausentes**
- Estandarización de formato

### Etapa 3: Análisis comparativo
- Comparación de actividad entre Springfield y Shelbyville
- Análisis de patrones por día de la semana
- Identificación de géneros populares por ciudad
- Distribución temporal de reproducciones

##  Estructura de datos

**Dataset:** `music_project_en.csv`

| Columna | Descripción |
|---------|-------------|
| `userID` | Identificador único de usuario |
| `Track` | Título de la canción |
| `artist` | Nombre del artista |
| `genre` | Género musical |
| `City` | Ciudad del usuario (Springfield/Shelbyville) |
| `time` | Hora de reproducción (HH:MM:SS) |
| `Day` | Día de la semana |

##  Tecnologías utilizadas

- **Python 3.x** - Lenguaje de programación
- **Pandas** - Manipulación y análisis de datos
- **Jupyter Notebook** - Ambiente de desarrollo

##  Proceso de análisis

### 1. Exploración inicial
```python
# Cargar datos
df = pd.read_csv('music_project_en.csv')

# Inspección básica
df.info()
df.head()
```

### 2. Limpieza de datos
- Estandarización de nombres de columnas
- Detección y eliminación de duplicados
- Identificación de valores nulos
- Validación de integridad

### 3. Análisis comparativo
- Agrupación por ciudad y día de la semana
- Cálculo de métricas de actividad
- Comparación de preferencias musicales
- Análisis de distribución temporal

##  Hipótesis probadas

1. **¿La actividad varía según el día de la semana?**
   - Análisis de reproducciones por día
   
2. **¿Existen diferencias entre Springfield y Shelbyville?**
   - Comparación de patrones de consumo
   
3. **¿Los géneros preferidos varían por ciudad?**
   - Ranking de géneros por ubicación

##  Aprendizajes clave

- **Primera experiencia con Pandas** - Carga, exploración y manipulación de DataFrames
- **Limpieza de datos reales** - Manejo de inconsistencias y valores faltantes
- **Análisis temporal** - Identificación de patrones por día/hora
- **Comparación de grupos** - Análisis entre diferentes segmentos
- **Pensamiento analítico** - Formular y probar hipótesis con datos




##  Habilidades demostradas

- **Pandas básico** - read_csv, info(), head(), describe()
- **Limpieza de datos** - Manejo de duplicados y nulos
- **Análisis exploratorio** - Identificación de patrones
- **Agrupaciones** - groupby() para comparaciones
- **Documentación** - Markdown para explicar hallazgos


**Proyecto:** Bootcamp Data Analysis - Introducción a Pandas  
**Autor:** Marcos - [@NachtD69](https://github.com/NachtD69)  
**Fecha:** 2026  
**Dataset:** Datos reales de streaming musical
