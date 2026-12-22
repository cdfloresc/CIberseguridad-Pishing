# Comparación del desempeño de algoritmos de aprendizaje automático para la detección de URLs de phishing a partir de conjuntos de datos públicos

*Enfoque metodológico de minería de datos explicable (SHAP), control de fuga de información y generalización fuera de distribución.*

**Autor:** Cristian Darwin Flores Cueva (Código: 215115)  
**Docente:** Ing. Ticona Yanqui Fidel Ernesto  
**Institución:** Universidad Nacional del Altiplano — Escuela Profesional de Ingeniería de Sistemas (2026)

## Estructura del repositorio

- `CODE/notebooks/`: Notebooks ejecutables que implementan las 8 fases de la metodología:
  1. `01_ingesta_y_limpieza.ipynb`: Recolección de URLs públicas (OpenPhish, Tranco, PhishTank, Majestic Million), normalización y deduplicación (`2 120` URLs únicas, `1 397` dominios).
  2. `02_particiones_y_auditoria_fuga.ipynb`: Extracción de 20 características léxicas/sintácticas, particiones (Aleatoria, Por Dominio con `GroupShuffleSplit`, Temporal y Otro Dataset) y auditoría de fuga de información.
  3. `03_modelado_y_evaluacion.ipynb`: Comparación de modelos interpretables (Regresión Logística, Árbol de Decisión) y de ensamble (Random Forest, XGBoost, LightGBM), brecha de generalización, Bootstrap IC 95 % y prueba de McNemar.
  4. `04_explicabilidad_shap.ipynb`: Explicabilidad global (*beeswarm*) y local (*waterfall*) mediante SHAP.
- `CODE/data/`: Corpus limpio (`corpus_limpio.csv`) y matriz de características (`features_corpus.csv`).
- `CODE/resultados/`: Tablas de resultados experimentales en CSV.
- `doc/latex/`: Código fuente LaTeX (`main.tex`, `referencias.bib`, figuras y escudo institucional) en formato APA 7.ª edición.
- `doc/latex.pdf`: Informe final compilado.
- `PDFs/`: Los 10 artículos científicos utilizados como antecedentes y referencias bibliográficas.
