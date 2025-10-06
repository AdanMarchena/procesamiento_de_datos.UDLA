# Examen — Reducción de Dimensionalidad y Aplicación Interactiva con Streamlit

## 📌 Descripción general
Este proyecto implementa una aplicación interactiva en **Streamlit** para explorar diferentes métodos de reducción de dimensionalidad (PCA, LDA, t-SNE y UMAP).  

La app incluye:
- Preprocesamiento de datos (limpieza, imputación opcional, escalado y codificación de categóricas).
- Selección de features numéricas.
- Visualización en 2D de embeddings con colores por target.
- Controles interactivos para los hiperparámetros de cada método.
- Métricas de evaluación (kNN accuracy en el embedding y silhouette score con k-means).
- Exportación de resultados (CSV y figuras).

---

## 📂 Dataset
El dataset utilizado corresponde al **Breast Cancer Wisconsin (Diagnostic)**, disponible en repositorios públicos de *machine learning*.  

- **Número de observaciones:** 569  
- **Número de variables:** 30 características numéricas + 1 target  
- **Target:** `diagnosis` →  
  - `M`: Maligno  
  - `B`: Benigno  
- **Ejemplos de features:** `radius_mean`, `texture_mean`, `perimeter_mean`, `area_mean`, `smoothness_mean`, etc.  
- Todas las variables numéricas se escalan antes de aplicar los métodos de reducción.

---

## ⚙️ Requisitos
El proyecto se desarrolló en Python 3.10+. Para instalar las dependencias:

```bash
pip install -r requirements.txt
```

---

## ▶️ Ejecución de la app
Desde la carpeta principal del proyecto:

```bash
cd app
streamlit run app.py
```

La aplicación se abrirá automáticamente en tu navegador en la dirección:  
👉 [http://localhost:8501](http://localhost:8501)

---

## 📑 Estructura del repositorio
```
.
├── app/
│   ├── app.py                  # Código principal de la aplicación Streamlit
│   ├── data/
│   │   └── Breast_cancer_dataset.csv   # Dataset por defecto
│   └── ...
├── requirements.txt            # Dependencias necesarias
├── README.md                   # Este archivo
└── answers_template.md         # Plantilla para respuestas teóricas
```

---

## ✨ Notas
- El dataset debe ser cargado manualmente por el usuario en la app.  
- Para usar **UMAP**, asegúrate de instalar también:  
  ```bash
  pip install umap-learn
  ```
- La exportación de imágenes con Plotly requiere `kaleido`:  
  ```bash
  pip install kaleido
  ```
