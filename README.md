# Sistema de Análisis Predictivo de Mermas mediante Machine Learning

Proyecto desarrollado en **Python** para la implementación de modelos de aprendizaje automático orientados a la predicción de montos de mermas. Utiliza técnicas de preprocesamiento de datos, ingeniería de características y algoritmos de regresión para entrenar, evaluar y comparar diferentes modelos predictivos.

La solución implementa tres algoritmos de Machine Learning: Regresión Lineal, Random Forest y XGBoost, incorporando métricas estadísticas, generación automatizada de informes y visualizaciones para facilitar la interpretación de los resultados.

## Características principales

- **Preparación de datos:** lectura y transformación de información desde archivos Excel.
- **Ingeniería de características:** extracción de año y mes a partir de fechas.
- **Preprocesamiento:** estandarización de variables numéricas mediante StandardScaler.
- **Codificación categórica:** transformación de variables mediante One-Hot Encoding.
- **Regresión Lineal:** implementación de un modelo predictivo lineal.
- **Random Forest:** entrenamiento mediante un conjunto de árboles de decisión.
- **XGBoost:** implementación de un algoritmo de Gradient Boosting.
- **Evaluación de modelos:** comparación mediante MSE, RMSE, MAE y R².
- **Informes automatizados:** generación de archivos Markdown con métricas, predicciones y análisis de errores.
- **Visualización de resultados:** generación de gráficos de predicciones, residuos, distribución de errores e importancia de características.
- **Comparación de modelos:** identificación del modelo con mayor coeficiente de determinación.

## Tecnologías utilizadas

| Tecnología | Aplicación |
|---|---|
| Python | Desarrollo del sistema |
| Pandas | Manipulación y procesamiento de datos |
| NumPy | Operaciones numéricas |
| Scikit-learn | Preprocesamiento y evaluación de modelos |
| Linear Regression | Modelo de regresión lineal |
| Random Forest | Modelo predictivo basado en árboles |
| XGBoost | Algoritmo de Gradient Boosting |
| Matplotlib | Visualización de resultados |
| Seaborn | Visualización estadística |
| OpenPyXL | Lectura de archivos Excel |

## Modelos de Machine Learning

El sistema implementa y compara tres algoritmos de regresión:

### 1. Regresión Lineal

Modelo estadístico utilizado como referencia para predecir el monto de las mermas a partir de las variables seleccionadas.

### 2. Random Forest Regressor

Algoritmo basado en múltiples árboles de decisión que permite identificar relaciones no lineales entre las variables y generar predicciones.

Configuración principal:
- `n_estimators = 100`
- `random_state = 42`

### 3. XGBoost Regressor

Algoritmo de Gradient Boosting que construye modelos secuenciales para mejorar progresivamente la capacidad predictiva.

Configuración principal:
- `n_estimators = 100`
- `learning_rate = 0.1`
- `max_depth = 3`
- `random_state = 42`
- `objective = reg:squarederror`

## Flujo de procesamiento

1. **Carga de datos:** lectura del archivo `mermas_actividad_unidad_2.xlsx`.
2. **Transformación temporal:** conversión de fechas y creación de características de año y mes.
3. **Selección de variables:** identificación de características predictoras y variable objetivo `merma_monto`.
4. **División de datos:** separación en conjuntos de entrenamiento (80 %) y prueba (20 %).
5. **Preprocesamiento:** estandarización de variables numéricas y codificación de variables categóricas.
6. **Entrenamiento:** ajuste de los tres modelos predictivos.
7. **Predicción:** generación de estimaciones sobre el conjunto de prueba.
8. **Evaluación:** cálculo y comparación de métricas de rendimiento.
9. **Visualización:** generación de gráficos estadísticos y análisis de residuos.
10. **Documentación:** exportación de informes individuales para cada modelo.

## Métricas de evaluación

Se utilizan cuatro métricas para comparar el rendimiento de los modelos:

| Métrica | Descripción |
|---|---|
| MSE | Error cuadrático medio |
| RMSE | Raíz del error cuadrático medio |
| MAE | Error absoluto medio |
| R² | Coeficiente de determinación |

Estas métricas permiten evaluar la precisión de las predicciones, analizar la magnitud de los errores y comparar la capacidad explicativa de cada algoritmo.

## Visualizaciones generadas

El sistema genera gráficos para analizar el comportamiento del modelo Random Forest:

- **Predicciones vs. valores reales:** comparación entre los montos reales y los estimados.
- **Análisis de residuos:** evaluación de las diferencias entre valores reales y predichos.
- **Distribución de errores:** visualización de la distribución estadística de los errores.
- **Importancia de características:** identificación de las variables con mayor importancia relativa para el modelo Random Forest.

## Informes generados

El programa genera automáticamente tres archivos Markdown:

| Archivo | Contenido |
|---|---|
| `prediccion_lr.md` | Resultados de Regresión Lineal |
| `prediccion_rf.md` | Resultados de Random Forest |
| `prediccion_xgb.md` | Resultados de XGBoost |

Cada informe contiene métricas de evaluación, interpretación de resultados, muestra de predicciones y estadísticas de errores.

## Requisitos

- Python 3.
- pip.
- Archivo de datos `mermas_actividad_unidad_2.xlsx`.

## Instalación y ejecución

### 1. Clonar el repositorio

```bash
git clone https://github.com/USUARIO/analisis-predictivo-mermas.git
```

### 2. Acceder al directorio

```bash
cd analisis-predictivo-mermas
```

### 3. Instalar las dependencias

```bash
pip install -r requirements.txt
```

### 4. Preparar los datos

Colocar el archivo `mermas_actividad_unidad_2.xlsx` en el directorio principal del proyecto.

### 5. Ejecutar el sistema

```bash
python main.py
```

Los nombres de los archivos deben coincidir con los utilizados en el repositorio.

## Resultados

Al finalizar la ejecución, el programa entrega:

- Comparación de rendimiento de los tres modelos predictivos.
- Métricas estadísticas de evaluación.
- Informes individuales en formato Markdown.
- Gráficos de predicciones y análisis de errores.
- Identificación de las características más importantes para Random Forest.

## Objetivo del proyecto

Aplicar técnicas de aprendizaje automático para desarrollar un sistema de análisis predictivo capaz de estimar montos de mermas a partir de variables temporales, geográficas y categóricas.

El proyecto busca demostrar la aplicación práctica de Python, análisis de datos y algoritmos de Machine Learning en un problema de predicción, proporcionando herramientas para evaluar y comparar diferentes enfoques de modelamiento.

## Autor

Proyecto de aplicación de **Ciencia de Datos y Machine Learning**, enfocado en el análisis predictivo, procesamiento de información y evaluación de modelos de regresión.

**Tecnologías:** Python · Pandas · NumPy · Scikit-learn · Random Forest · XGBoost · Matplotlib · Seaborn
