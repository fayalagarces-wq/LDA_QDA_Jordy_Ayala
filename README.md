# Comparación de LDA y QDA con el Wine Dataset

Proyecto de Aprendizaje Automático desarrollado por **Jordy Fabian Ayala Garcés**.

## Objetivo

Investigar e implementar el Análisis Discriminante Lineal (LDA) y el Análisis Discriminante Cuadrático (QDA), comparando su desempeño en un problema de clasificación multiclase.

## Contenido del repositorio

- `LDA_QDA_Wine_Jordy_Ayala.ipynb`: notebook comentado y listo para Google Colab.
- `wine_dataset.csv`: copia sin tratamiento de las 13 variables originales, la clase numérica y su nombre.
- `README.md`: instrucciones y resumen del proyecto.

## Dataset

Se utiliza el **Wine Dataset** de UCI, disponible mediante `sklearn.datasets.load_wine`. Tiene 178 observaciones, 13 variables químicas y 3 clases. El notebook también funciona sin cargar manualmente el CSV, porque obtiene los datos directamente desde scikit-learn.

## Cómo ejecutar en Google Colab

1. Subir `LDA_QDA_Wine_Jordy_Ayala.ipynb` a Google Drive.
2. Abrir el archivo con Google Colab.
3. Seleccionar **Entorno de ejecución > Ejecutar todas**.
4. No es necesario instalar paquetes adicionales en una sesión normal de Colab.

## Decisiones metodológicas

- División: 75 % entrenamiento y 25 % prueba.
- Estratificación: sí, para conservar la proporción de clases.
- Semilla: `random_state=21`.
- Tratamiento: no se aplicó normalización ni estandarización, conforme a la consigna.
- Métricas: accuracy, precisión macro, recall macro y F1-score macro.

## Principales resultados

| Modelo | Accuracy | Precisión macro | Recall macro | F1 macro |
|---|---:|---:|---:|---:|
| LDA | 0.9556 | 0.9537 | 0.9537 | 0.9537 |
| QDA | 1.0000 | 1.0000 | 1.0000 | 1.0000 |

En esta partición QDA obtuvo clasificación perfecta, mientras LDA cometió dos errores entre las clases 1 y 2. El resultado muestra la mayor flexibilidad de QDA, pero no implica que siempre sea mejor: al estimar una covarianza por clase requiere más datos y puede ser menos estable en problemas pequeños o ruidosos.
