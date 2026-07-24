# 🧮 Random Forest: Estudio por Simulación

Estudio experimental mediante simulación para analizar cómo los hiperparámetros `max_depth` y `n_estimators` afectan el desempeño predictivo, la descomposición del error y el costo computacional de un modelo Random Forest aplicado al dataset California Housing.

*Trabajo realizado para la asignatura de Cálculo Numérico y Simulación — Licenciatura en Ciencia de Datos, Universidad Austral.*

---

## 📌 Descripción

Los modelos de aprendizaje automático presentan múltiples hiperparámetros que influyen directamente en su capacidad predictiva y en los recursos necesarios para su entrenamiento.

Este proyecto propone un **estudio por simulación de un modelo Random Forest** con el objetivo de analizar experimentalmente cómo la profundidad máxima de los árboles (`max_depth`) y la cantidad de estimadores (`n_estimators`) afectan diferentes aspectos del modelo.

A través de un diseño experimental sistemático, se evaluaron múltiples combinaciones de hiperparámetros y se realizaron **30 réplicas por configuración**, permitiendo estudiar no solo el error predictivo, sino también la variabilidad de los resultados y el costo computacional asociado.

El análisis se desarrolló sobre el dataset **California Housing**, utilizando el error cuadrático medio (MSE) como métrica principal y complementándolo con un estudio de la descomposición del error en términos de sesgo y varianza.

---

## 🎯 Objetivos

### Objetivo general

Analizar mediante simulación el impacto de los hiperparámetros `max_depth` y `n_estimators` sobre el desempeño predictivo, la variabilidad y el costo computacional de un modelo Random Forest.

### Objetivos específicos

- Evaluar el efecto de la profundidad máxima de los árboles sobre el error de predicción.
- Analizar cómo la cantidad de árboles del ensamble afecta el desempeño del modelo.
- Estudiar la interacción entre `max_depth` y `n_estimators`.
- Analizar la descomposición del error en términos de sesgo y varianza.
- Evaluar la relación entre el número de estimadores y el tiempo de entrenamiento.
- Identificar configuraciones que permitan alcanzar un equilibrio entre desempeño predictivo y costo computacional.
- Contrastar los resultados experimentales con las hipótesis planteadas inicialmente.

---

## ❓ Pregunta de investigación

> **¿Cómo afectan `max_depth` y `n_estimators` al desempeño predictivo, la variabilidad y el costo computacional de un modelo Random Forest?**

Esta pregunta guía el diseño experimental y el análisis de los resultados obtenidos mediante simulación.

---

## 💡 Hipótesis

El estudio se estructura a partir de tres hipótesis principales:

### H1 — Profundidad de los árboles

Al aumentar `max_depth`, se espera que el MSE disminuya inicialmente debido a una mayor capacidad del modelo para capturar relaciones complejas. Sin embargo, a partir de cierta profundidad, el desempeño podría estabilizarse o deteriorarse debido al sobreajuste.

### H2 — Cantidad de árboles

Al aumentar `n_estimators`, se espera una mejora inicial en el desempeño predictivo del Random Forest, seguida de rendimientos decrecientes a medida que se incorporan nuevos árboles al ensamble.

### H3 — Costo computacional

Al aumentar `n_estimators`, se espera un incremento en el tiempo de entrenamiento debido a la necesidad de construir una mayor cantidad de árboles.

---

## 📊 Dataset

El análisis utiliza el dataset **California Housing**, disponible a través de `scikit-learn`.

El conjunto de datos contiene información sobre viviendas de California y se utiliza como problema de regresión para predecir el valor medio de las viviendas a partir de diferentes características socioeconómicas y geográficas.

### Características principales

- **Observaciones:** 20.640 viviendas.
- **Variables predictoras:** 8.
- **Tipo de problema:** Regresión.
- **Modelo analizado:** Random Forest Regressor.
- **Variable objetivo:** valor medio de las viviendas.

El dataset se obtiene directamente mediante las herramientas disponibles en `scikit-learn`, por lo que no es necesario almacenar una copia local del mismo dentro del repositorio.

---

## 🔬 Diseño experimental

El estudio se diseñó como un experimento factorial sobre dos hiperparámetros principales del modelo:

### `max_depth`

Se evaluaron diferentes niveles de profundidad máxima de los árboles:

- 2
- 3
- 5
- 7
- 10
- 15
- 20
- `None`

### `n_estimators`

Se analizaron diferentes cantidades de árboles:

- 10
- 25
- 50
- 100
- 200
- 300
- 500

Para cada combinación de hiperparámetros se realizaron **30 réplicas**, permitiendo evaluar la variabilidad de los resultados y obtener estimaciones más robustas del comportamiento del modelo.

En total, el experimento contempló:

> **8 configuraciones de `max_depth` × 7 configuraciones de `n_estimators` × 30 réplicas = 1.680 entrenamientos.**

Este diseño permite estudiar tanto los efectos individuales de cada hiperparámetro como su interacción.

---

## 📈 Métricas evaluadas

El análisis considera diferentes métricas para evaluar el comportamiento del modelo desde múltiples perspectivas.

### MSE de test

El **Mean Squared Error (MSE)** se utiliza como métrica principal para evaluar el desempeño predictivo del modelo sobre datos no utilizados durante el entrenamiento.

Un menor MSE representa un menor error cuadrático promedio de predicción.

### Sesgo²

Se analiza el componente asociado al sesgo del modelo para estudiar cómo la complejidad de los árboles influye en la capacidad de representar las relaciones presentes en los datos.

### Varianza

Se evalúa la variabilidad de las predicciones obtenidas a partir de las diferentes réplicas del experimento.

### Tiempo de entrenamiento

Se registra el costo computacional asociado al entrenamiento de los modelos, permitiendo analizar el trade-off entre el incremento del número de árboles y el tiempo requerido para construir el ensamble.

---

## 📊 Resultados principales

El estudio experimental permitió identificar diferentes patrones en el comportamiento del Random Forest.

### Impacto de `max_depth`

La profundidad máxima de los árboles fue el hiperparámetro con mayor influencia sobre el desempeño predictivo.

Las configuraciones con profundidades bajas presentaron un comportamiento asociado al **subajuste**, debido a la limitada capacidad de los árboles para representar relaciones complejas.

Al aumentar la profundidad, el MSE disminuyó considerablemente hasta alcanzar una zona de estabilización.

Esto evidencia que `max_depth` controla en gran medida la complejidad del modelo y tiene un impacto directo sobre el equilibrio entre sesgo y varianza.

### Impacto de `n_estimators`

El aumento de la cantidad de árboles produjo una mejora inicial del desempeño predictivo.

Sin embargo, los resultados muestran que esta mejora presenta **rendimientos decrecientes**: una vez alcanzada una cantidad suficiente de estimadores, incorporar nuevos árboles genera mejoras marginales en el MSE.

Por lo tanto, aumentar indefinidamente `n_estimators` no necesariamente representa una estrategia eficiente.

### Costo computacional

El incremento de `n_estimators` se relacionó con un aumento del tiempo necesario para entrenar el modelo.

Esto evidencia un trade-off entre:

- desempeño predictivo;
- cantidad de árboles;
- tiempo de entrenamiento.

En consecuencia, una configuración adecuada debe buscar un equilibrio entre la mejora obtenida y el costo computacional adicional.

### Sesgo y varianza

La descomposición del error permitió observar cómo cambia el comportamiento del modelo a medida que aumenta su complejidad.

En configuraciones con árboles poco profundos, el **sesgo** tiene una mayor relevancia debido a la limitada capacidad de aprendizaje del modelo.

Al aumentar la profundidad, el modelo adquiere mayor flexibilidad y el error asociado al sesgo disminuye, mientras que la contribución de la variabilidad adquiere mayor importancia.

---

## 🧩 Visualizaciones

Los principales resultados gráficos generados durante el experimento se encuentran en:

```text
output/figures/
```

Entre las visualizaciones desarrolladas se incluyen:

- Análisis de la relación entre cantidad de árboles y tiempo de entrenamiento.
- Descomposición del error.
- Evolución del MSE según la cantidad de árboles.
- Comparación entre MSE de entrenamiento y test.
- Evolución del MSE según la profundidad máxima de los árboles.

Los resultados numéricos consolidados de los experimentos se encuentran en:

```text
output/metrics_summary.csv
```

---

## 💡 Conclusiones

El estudio por simulación permitió analizar de manera sistemática el efecto de los principales hiperparámetros del Random Forest.

Los resultados obtenidos permiten concluir que:

- `max_depth` es el hiperparámetro con mayor impacto sobre el desempeño del modelo.
- Profundidades demasiado bajas generan modelos con capacidad insuficiente y comportamiento asociado al subajuste.
- Aumentar la profundidad mejora el desempeño hasta alcanzar una zona de estabilización.
- Incrementar `n_estimators` mejora inicialmente el desempeño predictivo.
- La incorporación de nuevos árboles presenta rendimientos decrecientes.
- Un mayor número de árboles implica un mayor costo computacional.
- El ajuste de hiperparámetros debe considerar simultáneamente el error predictivo y los recursos necesarios para el entrenamiento.
- El enfoque de simulación permite estudiar empíricamente el comportamiento del modelo y comprender el trade-off entre complejidad, desempeño, variabilidad y costo computacional.

En conjunto, el experimento muestra que el objetivo no consiste simplemente en maximizar la complejidad del modelo, sino en encontrar una configuración que ofrezca un **equilibrio adecuado entre capacidad predictiva y eficiencia computacional**.

---

## 🛠️ Tecnologías

- **Python**
- **Jupyter Notebook**
- **NumPy**
- **Pandas**
- **Matplotlib**
- **Seaborn**
- **Scikit-learn**

El modelo principal utilizado fue:

```python
RandomForestRegressor
```

El dataset fue obtenido mediante:

```python
fetch_california_housing()
```

---

## 📁 Estructura del repositorio

```text
simulation-and-numerical-methods/
│
├── analysis/
│   └── simulation_analysis.ipynb
│
├── assets/
│   └── (recursos visuales para la GitHub Page)
│
├── output/
│   ├── figures/
│   │   ├── arboles_tiempo.png
│   │   ├── Descomposicion.png
│   │   ├── MSE_cantidad_arboles_distribucion.png
│   │   ├── MSE_entrenamiento_test.png
│   │   └── MSE_test_profundidad.png
│   │
│   └── metrics_summary.csv
│
├── presentation/
│   └── Presentación.pdf
│
├── .gitignore
├── index.html
├── README.md
└── requirements.txt
```

---

## 📑 Documentación

- 📊 **Análisis completo:** [`simulation_analysis.ipynb`](./analysis/simulation_analysis.ipynb)
- 🎞️ **Presentación:** [`Presentación.pdf`](./presentation/Presentación.pdf)
- 📈 **Resultados y métricas:** [`metrics_summary.csv`](./output/metrics_summary.csv)
- 🖼️ **Visualizaciones:** [`output/figures/`](./output/figures/)

---

## 🚀 Visualizar el proyecto

🌐 **GitHub Pages:** [Ver proyecto]([https://<usuario>.github.io/<repositorio>/](https://matifasolato.github.io/simulation-and-numerical-methods/))

---

## 👤 Autores

- **Fasolato, Matías** — [@MatiFasolato](https://github.com/MatiFasolato)
- **Almirón, Santino** — [@SantinoAlmironNanni](https://github.com/santialmironn)
- **Castillo, Juan Ignacio** — [@castillojuanignacio](https://github.com/castillojuanignacio)
- **Torregiani, Bautista** — [@BautistaTorregiani](https://github.com/BautistaTorregiani)

---

*Proyecto académico desarrollado en el marco de la Licenciatura en Ciencia de Datos — Universidad Austral.*
