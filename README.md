# 🎧 Análisis de canciones de Spotify – ¿Qué hace que una canción sea popular?

## 📌 Objetivo
El objetivo de este proyecto es analizar qué factores influyen en la popularidad de las canciones utilizando un dataset de Spotify.

---

## 📊 Dataset
- Fuente: Spotify Tracks Dataset (Kaggle)
- Más de 114.000 canciones
- 21 variables, incluyendo:
  - características de audio (energy, danceability, loudness, valence, etc.)
  - metadatos (artista, nombre de la canción, contenido explícito)

---

## 🔍 Proceso

### 1. Limpieza de datos
- Eliminación de valores nulos (impacto mínimo en el dataset)
- Verificación de duplicados (no se encontraron)
- Revisión de tipos de datos y estructura general

### 2. Análisis Exploratorio de Datos (EDA)
- Análisis de la distribución de la popularidad
- Exploración de relaciones entre variables mediante gráficos
- Identificación de patrones y tendencias

### 3. Análisis de correlación
- Evaluación de la relación entre variables numéricas y la popularidad
- Comparación entre distintas características de audio

---

## 📈 Principales hallazgos

- La distribución de la popularidad está **sesgada hacia la izquierda**, lo que indica que la mayoría de las canciones tienen baja popularidad  
- Ninguna característica de audio presenta una correlación fuerte con la popularidad  
- Variables como **loudness, energy y danceability**, aunque intuitivamente relevantes, muestran una relación muy débil con la popularidad  
- Se observa una fuerte correlación entre **energy y loudness**, lo que refleja relaciones internas entre variables de audio  

---

## 🧠 Conclusión

Este análisis muestra que la popularidad de una canción no puede explicarse únicamente a partir de sus características de audio.

Si bien variables como la energía o la bailabilidad pueden parecer relevantes desde la intuición, los datos indican que no son buenos predictores por sí solas.

Esto sugiere que factores externos como:
- el reconocimiento del artista  
- la promoción y el marketing  
- las tendencias culturales  
- la exposición en plataformas  

probablemente tengan un impacto mucho mayor en la popularidad.

---

## 🛠️ Herramientas y tecnologías

- Python  
- Pandas  
- Matplotlib  
- Seaborn  
- Jupyter Notebook  

---

## 🚀 Aprendizajes

- No todas las intuiciones se confirman con datos  
- Correlación no implica causalidad  
- Muchos problemas del mundo real dependen de variables que no están presentes en el dataset  
- La importancia de validar hipótesis antes de sacar conclusiones  

---

## 📂 Estructura del proyecto
spotify-analysis/
│
├── data/
├── notebooks/
│ └── eda.ipynb
├── README.md


