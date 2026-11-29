# ConnectaTel Analysis - Sprint 6
TripleTen project concerning exploratory data analysis to detect patterns and outliers.

Este repositorio contiene el análisis realizado durante el proyecto final del Sprint 6: Análisis estadísticos para detectar patrones y valores atípicos.

📊 El dataset `usage` incluye 40,000 registros (llamadas y mensajes de texto) generados por usuarios de empresa de telecomunicaciones con presencia en México y Colombia durante 2024. 
Se realizará merge con dataset `users` que contiene los datos personales de 4000 usuarios registrados en la empresa.

⚠️ Ambos datasets tienen valores faltantes, sentinels, outliers y problemas de calidad diseñados para simular datos reales de la empresa.

## 📂 Contenido del repositorio
- `notebooks/telecom-analysis_submitted_version.ipynb`
  → Notebook principal con limpieza, EDA, distribuciones, outliers y conclusiones.

## ▶ Cómo abrir el notebook en Google Colab

Haz clic en el siguiente botón:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1ukJQJU95mjkVhgqJpTrL5Ur_ipTbgqv6?usp=sharing)

O:

1. Abre el archivo `.ipynb` en GitHub
2. Haz clic en **Open in Colab**

## 📘 Cómo reproducir el análisis

1. Abre `notebooks/telecom-analysis_submitted_version.ipynb`
2. Ejecuta las celdas en orden
3. El notebook carga automáticamente los datasets desde `/data/` o desde un enlace público (según corresponda)

## 🧠 Objetivo del análisis

- Identificar problemas de calidad de datos.
- Ejecutar limpieza básica y justificada.
- Analizar comportamientos, distribuciones y outliers.
- Generar insights para stakeholders con base en identificación de patrones de consumo.
