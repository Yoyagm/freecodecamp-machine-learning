# freeCodeCamp — Machine Learning with Python

Proyectos de la certificación [Machine Learning with Python](https://www.freecodecamp.org/learn/machine-learning-with-python/)
de freeCodeCamp, resueltos y ejecutados. Cada notebook incluye las salidas de la
ejecución, con la celda de test final ya superada.

| Proyecto | Notebook | Resultado |
|---|---|---|
| Linear Regression Health Costs Calculator | [`fcc_predict_health_costs_with_regression.ipynb`](fcc_predict_health_costs_with_regression.ipynb) | MAE 2027 (límite: < 3500) |
| Book Recommendation Engine using KNN | [`fcc_book_recommendation_knn.ipynb`](fcc_book_recommendation_knn.ipynb) | Test superado |
| Neural Network SMS Text Classifier | [`fcc_sms_text_classification.ipynb`](fcc_sms_text_classification.ipynb) | 98,1 % accuracy en validación |
| Cat and Dog Image Classifier | [`fcc_cat_dog.ipynb`](fcc_cat_dog.ipynb) | Ver salida del notebook (límite: ≥ 63 %) |

El quinto proyecto de la certificación, *Rock Paper Scissors*, vive en su propio
repositorio: [Yoyagm/boilerplate-rock-paper-scissors](https://github.com/Yoyagm/boilerplate-rock-paper-scissors).

## Enfoque de cada proyecto

**Health costs.** Las columnas categóricas pasan a número (`sex` y `smoker` a 0/1,
`region` a one-hot), división 80/20 y una red densa con una capa de normalización
adaptada a los datos de entrenamiento. Se optimiza directamente el MAE, que es la
métrica del reto.

**Book recommendation.** Se descartan usuarios con menos de 200 valoraciones y
libros con menos de 100 para quedarse con la parte densa de la matriz. Se
construye una matriz dispersa libro × usuario y se buscan vecinos por distancia
coseno con `NearestNeighbors`.

**SMS classifier.** `TextVectorization` + `Embedding` + LSTM bidireccional. El
conjunto tiene un 13 % de spam, así que se pesa la clase minoritaria para que el
modelo no se limite a responder "ham".

**Cat and dog.** CNN de tres bloques Conv2D/MaxPooling con aumento de datos
(rotación, desplazamiento, zoom, volteo) sobre las 2000 imágenes de
entrenamiento, que es la única forma de que no se sobreajuste con tan pocos datos.

## Cómo ejecutarlos

Los notebooks están pensados para [Google Colab](https://colab.research.google.com/),
que es donde los plantea freeCodeCamp. También corren en local:

```sh
python3 -m venv .venv
./.venv/bin/pip install tensorflow tf_keras pandas scikit-learn matplotlib jupyter
./.venv/bin/jupyter notebook
```

Dos ajustes respecto a las plantillas originales, ambos por la edad del curso
(2020) y ninguno en las celdas de test:

- **SMS:** la plantilla instalaba `tf-nightly` (entonces hacía falta para
  `TextVectorization`) y `tensorflow-datasets`, que nunca se usa. Se han quitado.
- **Cat and dog:** `ImageDataGenerator` desapareció en Keras 3, así que el
  notebook fija `TF_USE_LEGACY_KERAS=1` y usa `tf_keras` (Keras 2).

Ejecutados con Python 3.9 y TensorFlow 2.20 sobre macOS (CPU).
