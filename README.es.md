# 🧠 Clasificación de Tweets Depresivos

Este proyecto utiliza técnicas de procesamiento de lenguaje natural (NLP) para identificar si un tweet contiene o no contenido potencialmente depresivo. Se han probado dos modelos de clasificación y se ha seleccionado el que mejor resultado ha dado.

---

## 🎯 Objetivo

Clasificar automáticamente tweets como:
- `0` → No depresivo
- `1` → Potencialmente depresivo

---

## 📦 Datos

- Dataset con más de 10.000 tweets etiquetados.
- Variable objetivo: `label` (0 o 1).

---

## 🧹 Limpieza y preprocesamiento

- Conversión a minúsculas
- Eliminación de menciones, URLs, signos de puntuación y números
- Eliminación de stopwords
- Corrección de elongaciones (ej. “sooooo” → “so”)
- Métricas de longitud del texto
- Nubes de palabras por clase

---

## ✂️ División de datos

- División en **train/test** (80/20) con `stratify=y`.
- Solo se generan nubes y métricas con los datos de entrenamiento para evitar fuga de información.

---

## 🧠 Modelos probados

### 📌 Multinomial Naive Bayes
- **Accuracy**: 95.06 %
- **F1-score clase 1** (depresivo): 87.61 %
- Comentario: buen resultado, pero el recall en la clase depresiva es bajo.

### ✅ Support Vector Machine (LinearSVC)
- **Accuracy**: ~99 %
- **F1-score clase 1**: muy alto
- Comentario: mejor equilibrio entre precisión y recall → modelo seleccionado

---

## 📈 Vectorización TF-IDF

- `ngram_range=(1,2)`
- `max_df=0.95`, `min_df=5`
- `max_features=20000`
- `sublinear_tf=True`, `norm="l2"`

---

## 📌 Modelo final seleccionado

Se selecciona el modelo **SVM (LinearSVC)** por ofrecer un rendimiento más equilibrado en ambas clases, especialmente en la clase depresiva, que es la más importante en este proyecto.

---

## 🔮 Mejoras futuras

- Ajuste de hiperparámetros (GridSearch o similares)
- Uso de **embeddings** para enriquecer las representaciones de texto
- Aplicación de modelos preentrenados como **BERT**

---

## 📁 Archivos generados

- `models/NB_model.pkl`
- `models/SVM_model.pkl`
- `data/vectorizer/tfidf_vectorizer.pkl`

---

## 🧪 Requisitos

Instalación de dependencias necesarias:

```bash
pip install -r requirements.txt
