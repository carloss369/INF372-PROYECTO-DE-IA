# INF372 – Proyecto de IA

**Autor:** Callizaya Rosas Carlos Javier
Facultad de Ciencias Puras y Naturales (FCPN) – UMSA

Proyecto final de Inteligencia Artificial: clasificación de títulos del catálogo de Netflix
(Película vs. Serie) con aprendizaje automático, más el requisito 10: problemas de N-caballos y
N-reinas resueltos con búsqueda y recocido simulado.

## Contenido

| Archivo | Descripción |
|---|---|
| `proyecto_final_ia_completo.ipynb` | Notebook único con todo el proyecto (secciones 1–10: Netflix; sección 11: N-caballos y N-reinas) |
| `netflix_titles.csv` | Dataset de títulos de Netflix |
| `articulo_investigacion.docx` | Artículo de investigación con la metodología y los resultados |

## Cómo ejecutarlo en Google Colab

1. Sube la carpeta con estos archivos a **Mi unidad** de Google Drive con el nombre `netflix1`.
2. Abre `proyecto_final_ia_completo.ipynb` con **Google Colaboratory**.
3. Menú **Entorno de ejecución → Ejecutar todas** y acepta el permiso de acceso a Drive.

La primera celda monta Drive y trabaja dentro de `/content/drive/MyDrive/netflix1`. Las figuras se
guardan ahí mismo, y los resultados en `resultados/`. La ejecución completa tarda unos 20–40 minutos
(la búsqueda de hiperparámetros del SVM es la parte más lenta).

## Ejecución local

```bash
pip install pandas numpy scikit-learn imbalanced-learn matplotlib seaborn joblib jupyter
jupyter notebook proyecto_final_ia_completo.ipynb
```

Fuera de Colab, el notebook usa la carpeta actual como carpeta de trabajo.
