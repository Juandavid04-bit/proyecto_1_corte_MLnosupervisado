# Heart Disease — Análisis Probabilístico

## Proyecto de Aprendizaje de Máquina No Supervisado

Este proyecto busca analizar un conjunto de datos de pacientes para entender qué características están relacionadas con la presencia de una enfermedad cardíaca.

El análisis se realizó utilizando diferentes conceptos de probabilidad y estadística vistos durante el curso, con el objetivo de interpretar los resultados y entender cómo cambia la probabilidad de enfermedad cuando se obtiene nueva información del paciente.

---

## 🎯 Objetivo

El objetivo principal es analizar los datos de pacientes con posibles enfermedades cardíacas y utilizar diferentes herramientas probabilísticas para identificar patrones importantes.

También se busca entender cómo una probabilidad inicial puede cambiar cuando se incorporan nuevas evidencias clínicas.

---

## 📊 Dataset

Para el proyecto se utilizó el **Heart Disease Dataset**, específicamente la base de Cleveland del UCI Machine Learning Repository.

El dataset contiene:

- **303 pacientes**
- **14 variables**
- Información relacionada con características demográficas, síntomas y resultados de pruebas clínicas.
- Una variable que indica la presencia o ausencia de enfermedad cardíaca.

La variable objetivo se trabajó de la siguiente manera:

- `0` → No presenta enfermedad cardíaca.
- `1` → Presenta enfermedad cardíaca.

### Algunas de las variables utilizadas

| Variable | Descripción |
|---|---|
| `age` | Edad del paciente |
| `sex` | Sexo |
| `cp` | Tipo de dolor de pecho |
| `trestbps` | Presión arterial en reposo |
| `chol` | Colesterol |
| `thalach` | Frecuencia cardíaca máxima |
| `exang` | Angina inducida por ejercicio |
| `oldpeak` | Depresión del segmento ST |
| `ca` | Vasos principales observados |
| `thal` | Resultado de la prueba de talio |

---

## 🧠 Conceptos trabajados

En el proyecto se aplicaron los siguientes conceptos:

1. Probabilidad condicional
2. Teorema de Bayes
3. Verosimilitud y Máxima Verosimilitud (MLE)
4. Distribuciones paramétricas
5. Esperanza y varianza
6. Independencia y correlación
7. Prior y posterior
8. Entropía
9. Entropía cruzada
10. Divergencia KL

Estos conceptos se aplicaron directamente sobre los datos para obtener resultados e interpretarlos desde el contexto de riesgo cardíaco.

---

## 🔎 Principales resultados

Algunos de los resultados más importantes fueron:

- La probabilidad general de enfermedad cardíaca fue de **45.87%**.
- Para pacientes con dolor de pecho asintomático, la probabilidad de enfermedad fue de **72.92%**.
- Cuando se presentó angina inducida por ejercicio, la probabilidad aumentó a **76.77%**.
- Al incorporar diferentes evidencias mediante Bayes, la probabilidad llegó aproximadamente al **97.55%**.
- La frecuencia cardíaca máxima promedio fue de **139.26 lpm** en pacientes con enfermedad y **158.38 lpm** en pacientes sin enfermedad.
- Se encontró una relación significativa entre sexo y enfermedad, con **χ² = 22.043** y **p = 0.000003**.
- La entropía de la variable enfermedad fue de **0.9951 bits**.
- La entropía condicional teniendo en cuenta el tipo de dolor de pecho fue de **0.7901 bits**.
- La entropía cruzada fue de **0.3494** en entrenamiento y **0.3738** en prueba.
- La divergencia KL del colesterol fue de **0.0797 bits**, mostrando que esta variable por sí sola no separa muy bien a los pacientes con y sin enfermedad.

---
