# Sprint 13 – Proyecto Avanzado: Automatización y Dashboards Dinámicos

## 📄 Descripción
Proyecto avanzado del **Bootcamp de Data Analytics – TripleTen (2025)** orientado a la **automatización de flujos de datos y visualización en tiempo real**.  
El objetivo fue construir un **pipeline analítico automatizado**, capaz de recolectar información desde APIs externas, procesarla con Python y actualizar dashboards interactivos en Streamlit y Tableau sin intervención manual.

Este sprint representa la transición entre **Data Analyst** y **Data Automation Specialist**, combinando integración de sistemas, análisis y presentación visual continua.

---

## 🎯 Objetivo general
Diseñar y desplegar una solución integral que automatice la obtención, limpieza y visualización de datos, asegurando actualizaciones periódicas, reducción de errores y disponibilidad de información estratégica en tiempo real.

---

## 🧩 Contexto del caso
Una agencia de turismo digital necesita monitorear diariamente:
- Reservaciones confirmadas  
- Ocupación hotelera por destino  
- Opiniones de clientes desde plataformas externas (API de TripAdvisor / Google Reviews)  
- Ingresos y proyección de ventas  

La empresa busca un **sistema automatizado de reportes** que combine datos internos y externos en un dashboard centralizado.

---

## 🧠 Metodología

1. **Integración y recolección**
   - Conexión a APIs externas (requests, json).  
   - Extracción automática de datos financieros desde Google Sheets.  
   - Consolidación de datasets históricos con datos nuevos mediante `pandas.concat()`.

2. **Transformación y limpieza**
   - Normalización de campos y formatos de fechas.  
   - Estandarización de destinos y eliminación de duplicados.  
   - Generación de métricas diarias (ocupación, ingresos, satisfacción promedio).

3. **Automatización del pipeline**
   - Script diario ejecutado con **n8n** o **cron job** (Google Apps Script).  
   - Carga automática de archivos a Google Drive y actualización del dashboard.  

4. **Visualización dinámica**
   - Dashboard principal en **Streamlit**, con filtros por destino, mes y canal de venta.  
   - Sincronización de métricas clave en **Tableau Public** (modo lectura ejecutiva).  

---

## 📊 Resultados principales
- **Actualización automática cada 24 h** del dashboard sin intervención manual.  
- Reducción del tiempo de generación de reportes de **3 horas a 15 minutos**.  
- Integración de fuentes heterogéneas (APIs, CSV, Google Sheets).  
- Mayor visibilidad del desempeño comercial con métricas en tiempo real.  
- Mejora del proceso de toma de decisiones en las áreas de ventas y marketing.

---

## 📈 Conclusiones
Este proyecto demuestra la capacidad de combinar **análisis, ingeniería ligera y automatización** en una misma solución.  
Los dashboards dinámicos permiten monitorear resultados y detectar anomalías de forma inmediata, consolidando una cultura organizacional **data-driven**.

---

## 🧰 Herramientas y tecnologías
- **Lenguaje:** Python  
- **Librerías:** pandas · requests · json · matplotlib · seaborn  
- **Automatización:** n8n · Google Apps Script · Cron jobs  
- **APIs externas:** TripAdvisor · Google Reviews · Google Sheets API  
- **Visualización:** Streamlit · Tableau Public  
- **Control de versiones:** Git · GitHub  

---
