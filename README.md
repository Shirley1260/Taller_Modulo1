# 🌍 Análisis de Salud Mundial

**Autor:** Shirley Mercedes Tapia  

---

## 📌 Objetivo del proyecto

El objetivo de este proyecto es analizar un dataset de salud mundial para identificar patrones, relaciones y diferencias entre países en indicadores clave como la esperanza de vida, el gasto en salud y la mortalidad infantil.

Se busca comprender cómo variables relacionadas con el acceso a servicios de salud influyen en la calidad de vida de la población.

---

## 📊 Descripción del dataset

El dataset contiene información de aproximadamente **159 países** a nivel mundial.

Incluye variables relevantes como:

- **Esperanza de vida:** promedio de años que vive la población  
- **Gasto en salud (USD):** inversión en salud por país  
- **Mortalidad infantil:** número de muertes infantiles  
- **Médicos por cada 1000 habitantes:** acceso a personal médico  
- **Porcentaje de vacunación:** cobertura de vacunación  
- **Nivel de ingresos:** clasificación económica del país  
- **Región:** ubicación geográfica  

📌 **Fuente:** Dataset académico con fines educativos para análisis de datos.

---

## 🧹 Metodología y proceso de análisis

El análisis se desarrolló en varias etapas:

### 🔹 1. Carga y exploración de datos
- Se utilizó la librería Pandas para cargar el dataset (`read_csv`)  
- Se analizaron las dimensiones del dataset (`shape`)  
- Se revisaron los tipos de datos (`dtypes`)  
- Se identificaron valores faltantes (`isnull().sum()`)  

### 🔹 2. Limpieza de datos
- Se detectaron valores nulos en varias columnas numéricas  
- Se decidió reemplazar los valores faltantes utilizando la **media** de cada columna  
- Esta decisión se tomó para no perder información eliminando filas  
- Se verificó la limpieza comprobando que no existieran valores nulos  

### 🔹 3. Análisis estadístico
- Se calcularon medidas descriptivas (`describe`)  
- Se obtuvo el promedio de la esperanza de vida  
- Se identificaron valores máximos y mínimos en variables clave  
- Se calculó la mediana de la mortalidad infantil  

### 🔹 4. Transformación de datos
- Se creó una función personalizada para clasificar la esperanza de vida  
- Se generó una nueva columna llamada `categoria_vida`  
- Se clasificaron los países en categorías: Alta, Media y Baja  
- Se calcularon frecuencias y porcentajes de cada categoría  

### 🔹 5. Filtrado de datos
 - Filtré países de América mostrando columnas clave  
  - Conté países con esperanza de vida > 80 y revisé sus regiones  
  - Calculé el promedio de mortalidad infantil en países de ingresos bajos  
  - Conté países con vacunación > 90%   
  - Uso de filtros (`df[...]`) y selección de columnas  
  - Funciones básicas como `len()`, `mean()` y `value_counts()`  

## 🔹 6. Creación de nuevas columnas
- Se creó la columna `categoria_vida` aplicando la función `clasificar_esperanza_vida` sobre `esperanza_vida`.
-  Se contó cuántos países caen en cada categoría (`value_counts()`).
-  Se calculó el porcentaje que representa cada categoría (`value_counts(normalize=True) * 100`).

##  🔹 7. Agrupaciones con `groupby()`
- Se calculó la esperanza de vida promedio por región.
- Se calculó el gasto en salud promedio por nivel de ingresos.
- Se contó el número de países por región.
- Se identificó la región con mayor y menor esperanza de vida promedio.



## ▶️ Cómo ejecutar el proyecto

Para ejecutar este proyecto:

1. Descargar o clonar el repositorio:
   https://github.com/Shirley1260/taller-modulo1.git

2. Abrir la carpeta en Visual Studio Code  

3. Abrir el archivo `taller_modulo1.ipynb`  

4. Ejecutar todas las celdas (Restart & Run All)  

---

## 📈 Resultados y hallazgos

A partir del análisis realizado se concluye que:
 
- Los países con mayor número de médicos presentan **menor mortalidad infantil**.  
- Se evidencian **desigualdades significativas entre regiones**, especialmente en países con menores ingresos.  
- La vacunación tiene un impacto importante en la mejora de la calidad de vida.  
- La clasificación de esperanza de vida permite segmentar los países en niveles comparables.  



## 🛠 Tecnologías utilizadas

- Python  
- Pandas  
- Jupyter Notebook (VS Code)  
- Git  
- GitHub  

---

## 📂 Estructura del proyecto

- `taller_modulo1.ipynb` → Notebook con el análisis completo  
- `salud_mundial.csv` → Dataset utilizado  
- `README.md` → Documentación del proyecto  

---

## 📌 Conclusión

El análisis demuestra que la inversión en salud y el acceso a servicios médicos son factores determinantes en la calidad de vida de la población.  
El uso de herramientas como Python y Pandas permite explorar y comprender grandes volúmenes de datos de manera eficiente.

---
