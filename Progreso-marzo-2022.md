![](https://github.com/jmvega/tfg-jmartinez/blob/main/wiki/marzo2022/portada.png)

## Semana 1 (9/03/2022 - 16/03/2022)

**Objetivo:** mejorar la eficiencia de nuestro entrenamiento y analizar un rostro 3D para comprobar que nuestra hipótesis de distancias se cumple.

### Mejoras en el proceso del entrenamiento

En este apartado llevaremos a cabo **posibles mejoras** en el proceso de **entrenamiento**, con el objetivo principal de **mejorar el porcentaje de acierto** que actualmente el mejor resultado es **48%.**

#### Mejora 1 (uso de distancias 3D en vez de 2D)
En la última prueba, para calcular las distancias, únicamente estábamos usando las **variables (x, y)** de cada uno de los puntos elegidos. En cambio, MediaPipe además es capaz de predecir la **profundidad** de los puntos de la malla obteniendo así **coordenadas 3D (x, y, z).** La coordenada z representa la profundidad siendo el origen el centro de la cabeza.

```
# Matriz de confusión
[[ 40   9 193 294  75  57]
 [ 19  22 131 289  92 119]
 [ 11   8 923 230  81  53]
 [  6  13  78 671  80  28]
 [  9  13 126 426 189  28]
 [  9  14  71 113  12 354]]

              precision    recall  f1-score   support

           0       0.43      0.06      0.10       668
           1       0.28      0.03      0.06       672
           2       0.61      0.71      0.65      1306
           3       0.33      0.77      0.46       876
           4       0.36      0.24      0.29       791
           5       0.55      0.62      0.58       573

    accuracy                           0.45      4886
   macro avg       0.43      0.40      0.36      4886
weighted avg       0.44      0.45      0.39      4886
```
**Sorprendentemente** los resultados han sido todavía **peores** y he llegado a la conclusión de que **es culpa del dataset de imágenes**, así que la siguiente mejora será cambiar de imágenes al crear nuestro dataset de distancias.