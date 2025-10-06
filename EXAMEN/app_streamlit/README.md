# Dimensionality Reduction Explorer (Streamlit)

## Descripción
Aplicación Streamlit para el examen: preprocesamiento, PCA, LDA, t-SNE y UMAP sobre un dataset tabular con target.

## Estructura
- `app/app.py` : Código principal de la aplicación.
- `app/data/Breast_cancer_dataset.csv` : Dataset por defecto (copiado).
- `requirements.txt` : Requerimientos sugeridos.
- `answers_template.md` : Plantilla para el PDF con respuestas teóricas.

## Ejecución
```bash
cd app
pip install -r ../requirements.txt
streamlit run app.py
```

## Notas
- Si UMAP no está instalado, la sección UMAP mostrará un mensaje. Instalar con `pip install umap-learn`.
- El usuario debe completar el PDF teórico (answers_template.md) y convertirlo a PDF.
