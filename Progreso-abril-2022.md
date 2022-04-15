![](https://github.com/jmvega/tfg-jmartinez/blob/main/wiki/abril2022/portada.png)

## Semana 1 y 2 (30/03/2022 - 13/04/2022)
Estas semanas analizaremos el rendimiento de los diferentes modelos en la Raspberry Pi 4.

### Análisis del modelo de SVM+PCA en la Raspberry Pi 4
Los parámetros usados para entrenar el modelo de SVM son:
```
C=50
kernel='rbf'
gamma='scale'
```
#### Dataset con ángulos de [este](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8828335/) estudio.

```
[[ 4  0  1  0  1  2  0]
 [ 0  5  0  0  0  0  0]
 [ 3  0 10  0  0  0  0]
 [ 0  0  0  6  1  0  0]
 [ 1  0  0  1 10  0  0]
 [ 2  0  1  0  0  4  0]
 [ 0  1  0  1  0  0 12]]
              precision    recall  f1-score   support

           1       0.40      0.50      0.44         8
           2       0.83      1.00      0.91         5
           3       0.83      0.77      0.80        13
           4       0.75      0.86      0.80         7
           5       0.83      0.83      0.83        12
           6       0.67      0.57      0.62         7
           7       1.00      0.86      0.92        14

    accuracy                           0.77        66
   macro avg       0.76      0.77      0.76        66
weighted avg       0.79      0.77      0.78        66

Training time: 9.430408477783203ms
```

#### Dataset con todos los ángulos de la parte derecha de la cara
```
[[ 6  0  1  0  0  1  0]
 [ 1  4  0  0  0  0  0]
 [ 1  1 11  0  0  0  0]
 [ 0  0  0  6  1  0  0]
 [ 1  0  0  1 10  0  0]
 [ 2  0  1  0  0  4  0]
 [ 0  1  0  0  0  0 13]]
              precision    recall  f1-score   support

           1       0.55      0.75      0.63         8
           2       0.67      0.80      0.73         5
           3       0.85      0.85      0.85        13
           4       0.86      0.86      0.86         7
           5       0.91      0.83      0.87        12
           6       0.80      0.57      0.67         7
           7       1.00      0.93      0.96        14

    accuracy                           0.82        66
   macro avg       0.80      0.80      0.79        66
weighted avg       0.84      0.82      0.82        66

Training time: 11.322975158691406ms
```

#### Dataset con sólo los ángulos más influyentes de la parte derecha
```
[[ 5  0  1  0  0  2  0]
 [ 1  4  0  0  0  0  0]
 [ 1  0 11  0  0  1  0]
 [ 0  0  0  6  1  0  0]
 [ 1  1  0  2  8  0  0]
 [ 2  0  0  0  0  5  0]
 [ 0  1  0  0  0  0 13]]
              precision    recall  f1-score   support

           1       0.50      0.62      0.56         8
           2       0.67      0.80      0.73         5
           3       0.92      0.85      0.88        13
           4       0.75      0.86      0.80         7
           5       0.89      0.67      0.76        12
           6       0.62      0.71      0.67         7
           7       1.00      0.93      0.96        14

    accuracy                           0.79        66
   macro avg       0.76      0.78      0.76        66
weighted avg       0.81      0.79      0.79        66

Training time: 9.587287902832031ms
```

#### Dataset con todos los ángulos de la parte derecha de la cara (MEJORA)
Para conseguir esta mejora lo que he hecho es dividir el dataset en entrenamiento y prueba de manera estratificada, al tener un conjunto de datos desbalanceado mejoraremos el desepeño del entrenamiento de nuestro modelo. Además he reducido el número de características a 13 usando PCA.
```
[[ 6  0  2  0  0  1  0]
 [ 0  3  0  0  0  0  0]
 [ 0  0 12  0  0  0  0]
 [ 0  0  0  5  0  0  0]
 [ 0  0  0  1 13  0  0]
 [ 0  0  0  0  0  6  0]
 [ 0  0  0  0  0  0 17]]
              precision    recall  f1-score   support

           1       1.00      0.67      0.80         9
           2       1.00      1.00      1.00         3
           3       0.86      1.00      0.92        12
           4       0.83      1.00      0.91         5
           5       1.00      0.93      0.96        14
           6       0.86      1.00      0.92         6
           7       1.00      1.00      1.00        17

    accuracy                           0.94        66
   macro avg       0.94      0.94      0.93        66
weighted avg       0.95      0.94      0.94        66

Training time: 9.979248046875ms
```

### Análisis del modelo de KNN+PCA en la Raspberry Pi 4
Los parámetros usados para entrenar el modelo de KNN son:
```
n_neighbors=1
p=2
metric="minkowski"
```
#### Dataset con todos los ángulos de la parte derecha de la cara
```
[[ 6  0  0  0  0  2  0]
 [ 1  4  0  0  0  0  0]
 [ 3  0  9  0  0  1  0]
 [ 0  0  0  6  1  0  0]
 [ 0  0  0  1 11  0  0]
 [ 0  0  1  1  0  5  0]
 [ 0  1  0  0  0  0 13]]
              precision    recall  f1-score   support

           1       0.60      0.75      0.67         8
           2       0.80      0.80      0.80         5
           3       0.90      0.69      0.78        13
           4       0.75      0.86      0.80         7
           5       0.92      0.92      0.92        12
           6       0.62      0.71      0.67         7
           7       1.00      0.93      0.96        14

    accuracy                           0.82        66
   macro avg       0.80      0.81      0.80        66
weighted avg       0.84      0.82      0.82        66

Training time: 1.1467933654785156ms
```

#### Dataset con sólo los ángulos más influyentes de la parte derecha
```
[[ 5  1  0  0  0  2  0]
 [ 1  4  0  0  0  0  0]
 [ 4  0  8  0  0  1  0]
 [ 0  0  0  5  1  1  0]
 [ 0  1  0  1 10  0  0]
 [ 1  0  1  0  0  5  0]
 [ 0  1  0  0  0  0 13]]
              precision    recall  f1-score   support

           1       0.45      0.62      0.53         8
           2       0.57      0.80      0.67         5
           3       0.89      0.62      0.73        13
           4       0.83      0.71      0.77         7
           5       0.91      0.83      0.87        12
           6       0.56      0.71      0.63         7
           7       1.00      0.93      0.96        14

    accuracy                           0.76        66
   macro avg       0.74      0.75      0.74        66
weighted avg       0.80      0.76      0.77        66

Training time: 1.9958019256591797ms
```

### Análisis del modelo de MLP+PCA en la Raspberry Pi 4
Los parámetros usados para entrenar el modelo de MLP son:
```
activation="relu"
hidden_layer_sizes=(30) - sólo una capa oculta con 30 neuronas
solver="adam"
max_iter=1000
```
#### Dataset con todos los ángulos de la parte derecha de la cara
Aquí usaré PCA para reducir el número de características a 10
```
[[ 7  0  0  0  0  1  0]
 [ 1  4  0  0  0  0  0]
 [ 3  0 10  0  0  0  0]
 [ 0  0  0  7  0  0  0]
 [ 0  1  0  0 11  0  0]
 [ 1  0  0  0  0  6  0]
 [ 0  1  0  0  0  0 13]]
              precision    recall  f1-score   support

           1       0.58      0.88      0.70         8
           2       0.67      0.80      0.73         5
           3       1.00      0.77      0.87        13
           4       1.00      1.00      1.00         7
           5       1.00      0.92      0.96        12
           6       0.86      0.86      0.86         7
           7       1.00      0.93      0.96        14

    accuracy                           0.88        66
   macro avg       0.87      0.88      0.87        66
weighted avg       0.91      0.88      0.89        66

Training time: 3346.7094898223877ms
```

#### Dataset con sólo los ángulos más influyentes de la parte derecha
```
[[ 7  0  0  0  0  1  0]
 [ 1  4  0  0  0  0  0]
 [ 2  0 10  0  0  1  0]
 [ 0  0  0  5  1  1  0]
 [ 0  1  0  1 10  0  0]
 [ 1  0  1  0  0  5  0]
 [ 0  1  0  0  0  0 13]]
              precision    recall  f1-score   support

           1       0.64      0.88      0.74         8
           2       0.67      0.80      0.73         5
           3       0.91      0.77      0.83        13
           4       0.83      0.71      0.77         7
           5       0.91      0.83      0.87        12
           6       0.62      0.71      0.67         7
           7       1.00      0.93      0.96        14

    accuracy                           0.82        66
   macro avg       0.80      0.80      0.80        66
weighted avg       0.84      0.82      0.82        66

Training time: 3539.665460586548ms
```

#### Conclusiones

En cuanto a tiempo de entrenamiento, al ser un dataset muy pequeño, las diferencias son insignificantes. Entre los dos últimos test apenas hay 3 milisegundos de diferencia. En datasets más grandes si se notaría algo, ya que el último test obtiene una mejora del 18,1%.

Hablando de precisión, el modelo entrenado con todos los ángulos de la parte derecha de la cara es el que ha obtenido resultados más precisos. Esto me ha resultado un poco contradictorio, para mí lo esperado es que el último test obtuviese los mejores resultados al haber menos redundancia.

Y a continuación podemos ver una comparación del rendimiento en fps obtenido usando en tiempo real nuestro modelo.

![](https://github.com/jmvega/tfg-jmartinez/blob/main/wiki/abril2022/SVM-PCA-FPS.png)

No se puede ver una diferencia razonable entre las tres comparativas, donde fps_1.csv es el primer test, fps_2.csv es el segundo y fps_3.csv es el tercero.

