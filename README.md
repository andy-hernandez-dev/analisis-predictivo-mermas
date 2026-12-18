# Sistema de Análisis de Mermas y Evaluación Predictiva mediante Machine Learning

Proyecto desarrollado en Python para analizar pérdidas económicas asociadas a mermas en el sector retail y evaluar la aplicación de algoritmos de Machine Learning para estimar sus montos.

El sistema procesa información desde archivos Excel, realiza análisis exploratorio y agregaciones estadísticas de las mermas, identifica registros de magnitud excepcional y examina patrones por categoría, motivo, región, comuna, tienda y período.

Además, implementa y compara tres modelos de regresión: Regresión Lineal, Random Forest y XGBoost. La solución incorpora preprocesamiento mediante pipelines, ingeniería de características, evaluación estadística, visualizaciones y generación automatizada de informes para facilitar la interpretación de los resultados.

El proyecto diferencia el análisis descriptivo de las pérdidas históricas de la capacidad predictiva de los modelos, permitiendo identificar oportunidades de mejora operativa sin asumir que las estimaciones obtenidas son necesariamente fiables.

## Características principales

### 1. Preparación y diagnóstico de datos
- Lectura de información desde archivos Excel mediante Pandas y OpenPyXL.
- Conversión de fechas y eliminación de registros sin una fecha válida.
- Extracción de variables temporales: año y mes.
- Diagnóstico de la variable objetivo `merma_monto`.
- Identificación de valores positivos, negativos y ceros.
- Cálculo de rangos, sumas netas y sumas absolutas de las mermas.

### 2. Análisis descriptivo de pérdidas
- Cálculo de pérdidas totales mediante el valor absoluto de los montos registrados.
- Agrupación de pérdidas por mes, región, categoría, línea, motivo y tienda.
- Análisis combinado de región y categoría.
- Análisis de combinaciones de mes, región y categoría.
- Identificación de las categorías con mayores pérdidas acumuladas.
- Clasificación de categorías por severidad mediante el promedio de USD por registro.
- Comparación entre volumen total de pérdidas y severidad individual.

### 3. Diagnóstico de valores extremos
- Identificación de registros con valores absolutos superiores a USD 100.000.
- Inspección de los registros extremos por fecha, región, comuna, tienda, línea, categoría y motivo.
- Identificación de los cinco registros individuales de mayor magnitud.
- Cálculo de la participación porcentual de los valores extremos sobre el total absoluto.
- Exportación de los registros identificados a `outliers_forenses.csv`.

Los registros extremos se identifican para su inspección, pero no se eliminan automáticamente del conjunto de entrenamiento.

### 4. Modelos de Machine Learning
Implementación y comparación de tres algoritmos de regresión:

- Regresión Lineal.
- Random Forest Regressor.
- XGBoost Regressor.

### 5. Preprocesamiento mediante pipelines
- Estandarización de variables numéricas con `StandardScaler`.
- Codificación de variables categóricas mediante `OneHotEncoder`.
- Uso de `ColumnTransformer` para aplicar transformaciones según el tipo de variable.
- Integración del preprocesamiento y los modelos mediante pipelines de Scikit-learn.
- Manejo de categorías desconocidas mediante `handle_unknown='ignore'`.

### 6. Evaluación de modelos
Comparación de los algoritmos mediante:
- MSE: error cuadrático medio.
- RMSE: raíz del error cuadrático medio.
- MAE: error absoluto medio.
- R²: coeficiente de determinación.

También se calculan errores individuales y errores porcentuales de las predicciones, permitiendo examinar las diferencias entre los valores reales y estimados.

### 7. Importancia de características
- Extracción de la importancia relativa de las características del modelo Random Forest.
- Identificación de las 15 variables transformadas con mayor importancia.
- Generación de un ranking de importancia.
- Exportación de resultados a `feature_importance_rf.csv`.

La importancia de características se interpreta como una medida interna del modelo, no como evidencia de causalidad. También se consideran sus posibles distorsiones por valores extremos y categorías con pocos registros.

### 8. Informes y resúmenes automatizados
- Generación de informes individuales en formato Markdown para cada modelo.
- Registro de métricas estadísticas.
- Interpretación del coeficiente R².
- Muestra de las diez predicciones de mayor valor real.
- Análisis de errores mínimos, máximos y promedios.
- Generación de un resumen ejecutivo de resultados y recomendaciones operativas para el análisis de mermas.

## Tecnologías utilizadas

| Tecnología | Aplicación |
|---|---|
| Python | Desarrollo del sistema y procesamiento |
| Pandas | Manipulación, limpieza y agregación de datos |
| NumPy | Operaciones y cálculos numéricos |
| Scikit-learn | Preprocesamiento, pipelines y evaluación |
| Linear Regression | Modelo de regresión lineal |
| Random Forest | Modelo de regresión basado en árboles |
| XGBoost | Algoritmo de Gradient Boosting |
| Matplotlib | Generación de gráficos |
| Seaborn | Visualización estadística |
| OpenPyXL | Lectura de archivos Excel |

## Modelos de Machine Learning

El sistema implementa tres algoritmos de regresión para estimar la variable objetivo `merma_monto`.

### 1. Regresión Lineal

Modelo estadístico utilizado como referencia para evaluar la relación entre las variables predictoras y los montos de merma.

Configuración:
- Implementación mediante `LinearRegression` de Scikit-learn.

### 2. Random Forest Regressor

Algoritmo de aprendizaje por conjuntos que utiliza múltiples árboles de decisión para identificar relaciones no lineales y generar predicciones.

Configuración principal:

```python
RandomForestRegressor(
    n_estimators=100,
    random_state=42
)
```

El modelo también se utiliza para extraer la importancia relativa de las características y generar visualizaciones de interpretación.

### 3. XGBoost Regressor

Algoritmo de Gradient Boosting que construye árboles secuenciales, buscando reducir progresivamente los errores de predicción.

Configuración principal:

```python
XGBRegressor(
    n_estimators=100,
    learning_rate=0.1,
    max_depth=3,
    random_state=42,
    objective='reg:squarederror'
)
```

## Variables utilizadas

### Variable objetivo

`merma_monto`

Corresponde al monto de merma que el sistema busca estimar.

### Variables predictoras

**Numéricas:**
- `año`
- `mes`

**Categóricas:**
- `negocio`
- `seccion`
- `linea`
- `categoria`
- `abastecimiento`
- `region`
- `comuna`
- `tienda`
- `zonal`
- `motivo`
- `ubicación_motivo`

Las características temporales se extraen de la columna `fecha`. Las variables categóricas se transforman mediante One-Hot Encoding antes de ser utilizadas por los modelos.

## Flujo de procesamiento

1. **Carga de datos:** lectura del archivo `mermas_actividad_unidad_2.xlsx`.
2. **Preparación:** conversión de fechas y eliminación de registros con fechas inválidas.
3. **Ingeniería de características:** extracción del año y mes.
4. **Diagnóstico:** análisis de la distribución y los valores de `merma_monto`.
5. **Detección de valores extremos:** identificación de registros superiores a USD 100.000 en valor absoluto.
6. **Análisis descriptivo:** agregación de pérdidas por diferentes dimensiones del negocio.
7. **Análisis de severidad:** cálculo del monto absoluto promedio por registro.
8. **Visualización:** generación de gráficos de pérdidas y categorías.
9. **Selección de características:** definición de variables predictoras y variable objetivo.
10. **División de datos:** separación aleatoria en entrenamiento (80 %) y prueba (20 %), utilizando `random_state=42`.
11. **Preprocesamiento:** estandarización y codificación categórica.
12. **Entrenamiento:** ajuste de Regresión Lineal, Random Forest y XGBoost.
13. **Predicción:** estimación de los valores correspondientes al conjunto de prueba.
14. **Evaluación:** cálculo de MSE, RMSE, MAE y R².
15. **Análisis de errores:** cálculo de residuos y errores porcentuales.
16. **Interpretabilidad:** extracción de importancia de características de Random Forest.
17. **Documentación:** generación automática de informes Markdown y resúmenes ejecutivos.

## Métricas de evaluación

| Métrica | Descripción |
|---|---|
| MSE | Promedio de los errores cuadrados |
| RMSE | Raíz cuadrada del error cuadrático medio |
| MAE | Promedio de los errores absolutos |
| R² | Coeficiente de determinación del modelo |

Estas métricas permiten comparar el comportamiento de los algoritmos, cuantificar los errores y evaluar cuánto mejor o peor se desempeñan respecto de un modelo de referencia que predice la media de la variable objetivo.

Un R² negativo indica que el modelo obtiene un rendimiento inferior a ese baseline en el conjunto de prueba.

## Análisis descriptivo de pérdidas

El sistema genera diferentes agregaciones para estudiar la distribución de las pérdidas económicas.

| Análisis | Indicador |
|---|---|
| Por mes | Pérdida absoluta total y registros |
| Por región | Ranking de pérdidas regionales |
| Por categoría | Pérdidas acumuladas por producto |
| Por línea | Distribución de pérdidas por línea |
| Por motivo | Clasificación según causa registrada |
| Por tienda | Identificación de establecimientos con mayores pérdidas |
| Región y categoría | Identificación de combinaciones relevantes |
| Mes, región y categoría | Análisis conjunto de dimensiones |
| Categoría por severidad | USD promedio por registro |
| Motivo y categoría | Identificación de combinaciones con mayor impacto |

El indicador `usd_per_record` permite distinguir entre categorías que acumulan pérdidas por un elevado número de registros y aquellas que presentan montos individuales especialmente altos.

**Consideración metodológica:** las agregaciones se calculan utilizando `abs_merma = abs(merma_monto)`, mientras que los modelos predictivos utilizan `merma_monto` con su signo original. Por tanto, las pérdidas absolutas acumuladas no deben confundirse con la suma neta de los registros.

## Visualizaciones generadas

### Análisis descriptivo de pérdidas

- `top15_losses_by_category.png`: ranking de las 15 categorías con mayor pérdida absoluta acumulada.
- `top15_losses_total_vs_severity.png`: comparación entre pérdidas totales y USD por registro de las categorías.
- `top15_losses_region_category.png`: principales combinaciones de región y categoría.
- `top15_losses_by_store.png`: ranking de tiendas según pérdidas absolutas.
- `top15_losses_by_motive.png`: distribución de pérdidas por motivo.
- `top10_losses_motive_category.png`: diez combinaciones de motivo y categoría con mayores pérdidas.

### Evaluación de Random Forest

- `predicciones_vs_reales.png`: comparación entre montos reales y predicciones del modelo.
- `analisis_residuos.png`: distribución de residuos respecto de los valores predichos.
- `distribucion_errores.png`: distribución estadística de los errores de predicción.
- `importancia_caracteristicas_rf.png`: ranking de las 15 características más importantes para Random Forest.

Los gráficos permiten examinar tanto la distribución histórica de las pérdidas como el comportamiento del modelo seleccionado para el análisis de errores e importancia de características.

## Archivos generados

### Informes de predicción

| Archivo | Contenido |
|---|---|
| `prediccion_lr.md` | Métricas, predicciones e interpretación de Regresión Lineal |
| `prediccion_rf.md` | Métricas, predicciones e interpretación de Random Forest |
| `prediccion_xgb.md` | Métricas, predicciones e interpretación de XGBoost |

### Archivos CSV

| Archivo | Contenido |
|---|---|
| `outliers_forenses.csv` | Registros con mermas superiores a USD 100.000 en valor absoluto |
| `losses_by_month.csv` | Agregación mensual |
| `losses_by_region.csv` | Pérdidas por región |
| `losses_by_category.csv` | Pérdidas por categoría |
| `losses_by_line.csv` | Pérdidas por línea |
| `losses_by_motive.csv` | Pérdidas por motivo |
| `losses_by_store.csv` | Pérdidas por tienda |
| `losses_by_region_category.csv` | Pérdidas por región y categoría |
| `losses_by_month_region_category.csv` | Pérdidas por mes, región y categoría |
| `losses_by_category_severity.csv` | Ranking de categorías por severidad |
| `losses_by_motive_category.csv` | Pérdidas por motivo y categoría |
| `feature_importance_rf.csv` | Importancia de características de Random Forest |

### Resumen ejecutivo

`resumen_ryan.txt`

Contiene un resumen de los principales resultados económicos, categorías, motivos, tiendas, indicadores de severidad y limitaciones predictivas, junto con recomendaciones orientadas a la gestión de mermas.

## Resultados y limitaciones del análisis

El sistema permite identificar las categorías, motivos, regiones y tiendas que concentran las mayores pérdidas económicas, además de detectar registros individuales que requieren una revisión adicional.

En la ejecución actual, los tres modelos evaluados presentan coeficientes R² negativos. Esto significa que ninguno supera el baseline de la media en el conjunto de prueba y, por lo tanto, sus predicciones no deben considerarse pronósticos financieros fiables.

Entre las limitaciones identificadas se encuentran:

- Concentración temporal de los datos en un único mes.
- Presencia de una sola región en el conjunto analizado.
- Distribución de la variable objetivo con valores positivos y negativos.
- Presencia de valores extremos que pueden afectar el entrenamiento.
- Categorías con muy pocos registros, cuya importancia puede distorsionar la interpretación del modelo.

Por estas razones, el análisis descriptivo y las agregaciones estadísticas son actualmente más útiles para orientar decisiones operativas que las predicciones de los modelos.

Los resultados constituyen una evaluación experimental de Machine Learning y permiten identificar oportunidades para mejorar los datos, el diseño de las características y la estrategia de validación en futuras versiones.

## Requisitos

- Python 3.
- pip.
- Archivo de datos `mermas_actividad_unidad_2.xlsx`.
- Dependencias especificadas en `requirements.txt`.

### Instalación y ejecución

**1. Clonar el repositorio**

```bash
git clone https://github.com/andy-hernandez-dev/analisis-predictivo-mermas.git
```

**2. Acceder al directorio**

```bash
cd analisis-predictivo-mermas
```

**3. Instalar las dependencias**

```bash
pip install -r requirements.txt
```

**4. Preparar los datos**

Colocar el archivo `mermas_actividad_unidad_2.xlsx` en el directorio principal del proyecto.

El archivo debe contener las columnas utilizadas por el programa, incluyendo `fecha`, `merma_monto` y las variables categóricas definidas en la selección de características.

**5. Ejecutar el sistema**

```bash
python main.py
```

Al finalizar, los informes, tablas CSV y gráficos se generan en el directorio de ejecución.

## Objetivo del proyecto

Desarrollar una solución de análisis de datos que combine técnicas de procesamiento, análisis estadístico y Machine Learning para estudiar las pérdidas económicas asociadas a las mermas en el sector retail.

El proyecto busca:

- Identificar patrones de pérdidas por dimensiones del negocio.
- Reconocer categorías con altos niveles de pérdida acumulada y severidad.
- Detectar registros extremos que requieren auditoría.
- Implementar y comparar diferentes algoritmos de regresión.
- Evaluar objetivamente la capacidad predictiva de los modelos.
- Generar información estructurada que facilite la interpretación de resultados y la toma de decisiones operativas.

## Autor

Proyecto de aplicación de Ciencia de Datos y Machine Learning, enfocado en análisis de pérdidas económicas, procesamiento de información, modelamiento predictivo y evaluación estadística de algoritmos de regresión.

**Tecnologías:** Python · Pandas · NumPy · Scikit-learn · Random Forest · XGBoost · Matplotlib · Seaborn · OpenPyXL.
