![](https://github.com/jmvega/tfg-jmartinez/blob/main/wiki/abril2022/portada.png)

## ÍNDICE
[**SEMANAS 1 y 2 (30/03/2022 - 13/04/2022)**](https://github.com/jmvega/tfg-jmartinez/wiki/Progreso-abril-2022#semana-1-y-2-30032022---13042022)
* [Análisis del modelo de SVM+PCA en la Raspberry Pi 4](https://github.com/jmvega/tfg-jmartinez/wiki/Progreso-abril-2022#an%C3%A1lisis-del-modelo-de-svmpca-en-la-raspberry-pi-4)
     * [Dataset con ángulos de este estudio](https://github.com/jmvega/tfg-jmartinez/wiki/Progreso-abril-2022#dataset-con-%C3%A1ngulos-de-este-estudio)
     * [Dataset con todos los ángulos de la parte derecha de la cara](https://github.com/jmvega/tfg-jmartinez/wiki/Progreso-abril-2022#dataset-con-todos-los-%C3%A1ngulos-de-la-parte-derecha-de-la-cara)
     * [Dataset con sólo los ángulos más influyentes de la parte derecha](https://github.com/jmvega/tfg-jmartinez/wiki/Progreso-abril-2022#dataset-con-s%C3%B3lo-los-%C3%A1ngulos-m%C3%A1s-influyentes-de-la-parte-derecha)
     * [Dataset con todos los ángulos de la parte derecha de la cara (MEJORA)](https://github.com/jmvega/tfg-jmartinez/wiki/Progreso-abril-2022#dataset-con-todos-los-%C3%A1ngulos-de-la-parte-derecha-de-la-cara-mejora)
* [Análisis del modelo de KNN+PCA en la Raspberry Pi 4](https://github.com/jmvega/tfg-jmartinez/wiki/Progreso-abril-2022#an%C3%A1lisis-del-modelo-de-knnpca-en-la-raspberry-pi-4)
     * [Dataset con sólo los ángulos más influyentes de la parte derecha](https://github.com/jmvega/tfg-jmartinez/wiki/Progreso-abril-2022#dataset-con-s%C3%B3lo-los-%C3%A1ngulos-m%C3%A1s-influyentes-de-la-parte-derecha-1)
     * [Dataset con todos los ángulos de la parte derecha de la cara](https://github.com/jmvega/tfg-jmartinez/wiki/Progreso-abril-2022#dataset-con-todos-los-%C3%A1ngulos-de-la-parte-derecha-de-la-cara-1)
* [Análisis del modelo de MLP+PCA en la Raspberry Pi 4](https://github.com/jmvega/tfg-jmartinez/wiki/Progreso-abril-2022#an%C3%A1lisis-del-modelo-de-mlppca-en-la-raspberry-pi-4)
     * [Dataset con sólo los ángulos más influyentes de la parte derecha](https://github.com/jmvega/tfg-jmartinez/wiki/Progreso-abril-2022#dataset-con-s%C3%B3lo-los-%C3%A1ngulos-m%C3%A1s-influyentes-de-la-parte-derecha-2)
     * [Dataset con todos los ángulos de la parte derecha de la cara](https://github.com/jmvega/tfg-jmartinez/wiki/Progreso-abril-2022#dataset-con-todos-los-%C3%A1ngulos-de-la-parte-derecha-de-la-cara-2)
* [Conclusiones](https://github.com/jmvega/tfg-jmartinez/wiki/Progreso-abril-2022#conclusiones)
     * [Test SVM en tiempo real (Youtube vídeo)](https://github.com/jmvega/tfg-jmartinez/wiki/Progreso-abril-2022#test-svm-en-tiempo-real-youtube-v%C3%8Ddeo)
     * [Test KNN en tiempo real (Youtube vídeo)](https://github.com/jmvega/tfg-jmartinez/wiki/Progreso-abril-2022#test-knn-en-tiempo-real-youtube-v%C3%8Ddeo)
     * [Test MLP en tiempo real (Youtube vídeo)](https://github.com/jmvega/tfg-jmartinez/wiki/Progreso-abril-2022#test-mlp-en-tiempo-real-youtube-v%C3%8Ddeo)
* [En búsqueda de robustez para nuestra herramienta](https://github.com/jmvega/tfg-jmartinez/wiki/Progreso-abril-2022#en-b%C3%BAsqueda-de-robustez-para-nuestra-herramienta)
     * [Entrenamiento con SVM+PCA](https://github.com/jmvega/tfg-jmartinez/wiki/Progreso-abril-2022#entrenamiento-con-svmpca)
     * [Entrenamiento con KNN+PCA](https://github.com/jmvega/tfg-jmartinez/wiki/Progreso-abril-2022#entrenamiento-con-knnpca)
     * [Entrenamiento con MLP+PCA](https://github.com/jmvega/tfg-jmartinez/wiki/Progreso-abril-2022#entrenamiento-con-mlppca)
     * [Test SVM en tiempo real (Youtube vídeo)](https://github.com/jmvega/tfg-jmartinez/wiki/Progreso-abril-2022#test-svm-en-tiempo-real-youtube-v%C3%ADdeo-1)
     * [Test KNN en tiempo real (Youtube vídeo)](https://github.com/jmvega/tfg-jmartinez/wiki/Progreso-abril-2022#test-knn-en-tiempo-real-youtube-v%C3%ADdeo-1)
     * [Test MLP en tiempo real (Youtube vídeo)](https://github.com/jmvega/tfg-jmartinez/wiki/Progreso-abril-2022#test-mlp-en-tiempo-real-youtube-v%C3%ADdeo-1)

[**SEMANAS 2 Y 3 (13/04/2022 - 27/04/2022)**](https://github.com/jmvega/tfg-jmartinez/wiki/Progreso-abril-2022#semana-3-y-4-13042022---27042022)
* [Raspberry Pi OS 64 bits (bullseye)](https://github.com/jmvega/tfg-jmartinez/wiki/Progreso-abril-2022#raspberry-pi-os-64-bits-bullseye)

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
Para conseguir esta mejora lo que he hecho es dividir el dataset en entrenamiento y prueba de manera estratificada, al tener un conjunto de datos desbalanceado dividiendo de esta manera mejoraremos el desepeño del entrenamiento de nuestro modelo. Además he reducido el número de características a 13 usando PCA.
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

![](https://github.com/jmvega/tfg-jmartinez/blob/main/wiki/abril2022/SVM_learning_curve_allclasses.png)

### Análisis del modelo de KNN+PCA en la Raspberry Pi 4
Los parámetros usados para entrenar el modelo de KNN son:
```
n_neighbors=3
p=2
metric="minkowski"
```
#### Dataset con sólo los ángulos más influyentes de la parte derecha
```
[[ 3  0  5  0  0  1  0]
 [ 0  1  0  0  0  2  0]
 [ 1  0 10  0  1  0  0]
 [ 0  2  0  3  0  0  0]
 [ 0  0  0  0 14  0  0]
 [ 2  0  2  0  0  2  0]
 [ 0  0  0  0  0  0 17]]
              precision    recall  f1-score   support

           1       0.50      0.33      0.40         9
           2       0.33      0.33      0.33         3
           3       0.59      0.83      0.69        12
           4       1.00      0.60      0.75         5
           5       0.93      1.00      0.97        14
           6       0.40      0.33      0.36         6
           7       1.00      1.00      1.00        17

    accuracy                           0.76        66
   macro avg       0.68      0.63      0.64        66
weighted avg       0.76      0.76      0.75        66

Training time: 1.9893646240234375ms
```

#### Dataset con todos los ángulos de la parte derecha de la cara
Uso PCA para reducir el número de características a 9
```
[[ 4  0  3  0  1  1  0]
 [ 1  2  0  0  0  0  0]
 [ 2  0 10  0  0  0  0]
 [ 0  1  0  3  0  1  0]
 [ 0  0  0  0 14  0  0]
 [ 0  0  0  0  0  6  0]
 [ 0  0  0  0  0  0 17]]
              precision    recall  f1-score   support

           1       0.57      0.44      0.50         9
           2       0.67      0.67      0.67         3
           3       0.77      0.83      0.80        12
           4       1.00      0.60      0.75         5
           5       0.93      1.00      0.97        14
           6       0.75      1.00      0.86         6
           7       1.00      1.00      1.00        17

    accuracy                           0.85        66
   macro avg       0.81      0.79      0.79        66
weighted avg       0.85      0.85      0.84        66

Training time: 1.8169879913330078ms
```

![](https://github.com/jmvega/tfg-jmartinez/blob/main/wiki/abril2022/KNN_learning_curve_allclasses.png)

### Análisis del modelo de MLP+PCA en la Raspberry Pi 4
Los parámetros usados para entrenar el modelo de MLP son:
```
activation="relu"
hidden_layer_sizes=(30,30) - dos capas ocultas con 30 neuronas cada una
solver="adam"
max_iter=5000
```
#### Dataset con sólo los ángulos más influyentes de la parte derecha
```
[[ 6  0  3  0  0  0  0]
 [ 1  1  0  0  0  1  0]
 [ 2  0  9  0  1  0  0]
 [ 0  0  1  4  0  0  0]
 [ 0  0  0  1 13  0  0]
 [ 2  0  0  0  0  4  0]
 [ 0  0  0  0  0  0 17]]
              precision    recall  f1-score   support

           1       0.55      0.67      0.60         9
           2       1.00      0.33      0.50         3
           3       0.69      0.75      0.72        12
           4       0.80      0.80      0.80         5
           5       0.93      0.93      0.93        14
           6       0.80      0.67      0.73         6
           7       1.00      1.00      1.00        17

    accuracy                           0.82        66
   macro avg       0.82      0.74      0.75        66
weighted avg       0.83      0.82      0.82        66

Training time: 3471.203565597534ms
```

#### Dataset con todos los ángulos de la parte derecha de la cara
Aquí usaré PCA para reducir el número de características a 13
```
[[ 6  0  3  0  0  0  0]
 [ 0  1  0  0  0  2  0]
 [ 2  0 10  0  0  0  0]
 [ 0  0  0  5  0  0  0]
 [ 0  0  0  0 14  0  0]
 [ 2  0  0  0  0  4  0]
 [ 0  0  0  0  0  0 17]]
              precision    recall  f1-score   support

           1       0.60      0.67      0.63         9
           2       1.00      0.33      0.50         3
           3       0.77      0.83      0.80        12
           4       1.00      1.00      1.00         5
           5       1.00      1.00      1.00        14
           6       0.67      0.67      0.67         6
           7       1.00      1.00      1.00        17

    accuracy                           0.86        66
   macro avg       0.86      0.79      0.80        66
weighted avg       0.87      0.86      0.86        66

Training time: 2890.143632888794ms
```

![](https://github.com/jmvega/tfg-jmartinez/blob/main/wiki/abril2022/MLP_learning_curve_allclasses.png)

### Conclusiones

La primero que resalta nada más ver todos los resultados es que **en cualquiera de los tres tipos de entrenamiento**, los mejores resultados se obtienen usando el **dataset que tiene todos los ángulos de la parte derecha de la cara** y **reduciendo estos mediante PCA.**

Comparando **SVM**, **KNN** y **MLP**, según este estudio se ha conseguido **la mayor precisión con SVM** pero si vemos las **curvas de aprendizaje** estas nos dicen que **el modelo de KNN es el que menos overlifting tiene.** Agregar **más muestras** de entrenamiento podría ayudar a **reducir el overlifting.**

En cuanto a **tiempo de entrenamiento** el modelo de **KNN** es **muy superior** a **SVM** y **KNN**, es un **449.2 % más rápido que SVM** y un **158961.31 % más rápido que MLP**. Para nuestro dataset no es determinante, pero si en un futuro se aumentan las muestras de entrenamiento es algo a tener **muy en cuenta.**

Comparando los tres modelos haciendo **predicciones en tiempo real**, podemos ver que tienen un **rendimiento muy similar.**

![](https://github.com/jmvega/tfg-jmartinez/blob/main/wiki/abril2022/SVM-KNN-MLP-FPS.png)

#### Test SVM en tiempo real (Youtube vídeo)

[![](https://github.com/jmvega/tfg-jmartinez/blob/main/wiki/abril2022/testSVM1.png)](https://youtu.be/k9af4bg-PmI)

#### Test KNN en tiempo real (Youtube vídeo)

[![](https://github.com/jmvega/tfg-jmartinez/blob/main/wiki/abril2022/testKNN1.png)](https://youtu.be/UvVx7bc9F_o)

#### Test MLP en tiempo real (Youtube vídeo)

[![](https://github.com/jmvega/tfg-jmartinez/blob/main/wiki/abril2022/testMLP1.png)](https://youtu.be/h2QX7HEPbIo)

### En búsqueda de robustez para nuestra herramienta

Una vez realizados los estudios anteriores nos damos cuenta de que aunque se hayan obtenido **buenos resultados en el entrenamiento**, luego al probar los modelos con **sujetos reales no predice muy bien algunas clases**. Como nuestro objetivo es crear una herramienta que de alguna manera se pueda usar, buscaremos **más robustez eliminando las clases que den más problemas**. Dejaremos únicamente las emociones simples: **anger, happy, surprise, sadness**. Son las más **generales** y más **representativas**.

#### Entrenamiento con SVM+PCA
Los parámetros usados para entrenar el modelo de SVM son:
```
C=50
kernel='rbf'
gamma='scale'
```
PCA se ha usado para reducir el número de características a 15.
```
[[ 9  0  0  0]
 [ 0 14  0  0]
 [ 0  0  5  0]
 [ 1  0  0 16]]
              precision    recall  f1-score   support

           1       0.90      1.00      0.95         9
           5       1.00      1.00      1.00        14
           6       1.00      1.00      1.00         5
           7       1.00      0.94      0.97        17

    accuracy                           0.98        45
   macro avg       0.97      0.99      0.98        45
weighted avg       0.98      0.98      0.98        45

Training time: 3.9272308349609375ms
```

![](https://github.com/jmvega/tfg-jmartinez/blob/main/wiki/abril2022/SVM_learning_curve_4classes.png)

#### Entrenamiento con KNN+PCA
Los parámetros usados para entrenar el modelo de KNN son:
```
n_neighbors=3
p=2
metric="minkowski"
```
PCA se ha usado para reducir el número de características a 9.
```
[[ 7  1  1  0]
 [ 0 14  0  0]
 [ 0  0  5  0]
 [ 1  0  0 16]]
              precision    recall  f1-score   support

           1       0.88      0.78      0.82         9
           5       0.93      1.00      0.97        14
           6       0.83      1.00      0.91         5
           7       1.00      0.94      0.97        17

    accuracy                           0.93        45
   macro avg       0.91      0.93      0.92        45
weighted avg       0.94      0.93      0.93        45

Training time: 1.6300678253173828ms
```

![](https://github.com/jmvega/tfg-jmartinez/blob/main/wiki/abril2022/KNN_learning_curve_4classes.png)

#### Entrenamiento con MLP+PCA
Los parámetros usados para entrenar el modelo de MLP son:
```
activation="relu"
hidden_layer_sizes=(30,30,10) - dos capas ocultas con 30 neuronas cada una y una tercera con 10 neuronas.
solver="adam"
max_iter=5000
```
PCA se ha usado para reducir el número de características a 13.
```
[[ 8  1  0  0]
 [ 0 14  0  0]
 [ 0  0  5  0]
 [ 0  0  1 16]]
              precision    recall  f1-score   support

           1       1.00      0.89      0.94         9
           5       0.93      1.00      0.97        14
           6       0.83      1.00      0.91         5
           7       1.00      0.94      0.97        17

    accuracy                           0.96        45
   macro avg       0.94      0.96      0.95        45
weighted avg       0.96      0.96      0.96        45

Training time: 2157.1857929229736ms
```

![](https://github.com/jmvega/tfg-jmartinez/blob/main/wiki/abril2022/MLP_learning_curve_4classes.png)

#### Test SVM en tiempo real (Youtube vídeo)

[![](https://github.com/jmvega/tfg-jmartinez/blob/main/wiki/abril2022/testSVM2.png)](https://youtu.be/Nb5WXVX3TEQ)

#### Test KNN en tiempo real (Youtube vídeo)

[![](https://github.com/jmvega/tfg-jmartinez/blob/main/wiki/abril2022/testKNN2.png)](https://youtu.be/8Vw0ZZeBl_o)

#### Test MLP en tiempo real (Youtube vídeo)

[![](https://github.com/jmvega/tfg-jmartinez/blob/main/wiki/abril2022/testMLP2.png)](https://youtu.be/dRfAiaMa4Og)

## Semana 3 Y 4 (13/04/2022 - 27/04/2022)
Durante estas semanas se encuentran mis intentos de conseguir **instalar ROS2** en la **Raspberry Pi 4**. En [Diciembre de 2021](https://github.com/jmvega/tfg-jmartinez/wiki/Progreso-diciembre-2021#semana-5-23122021---30122021) conseguí instalar **ROS Noetic** en la versión de 32 bits de Raspberry Pi OS (buster), pero actualmente me propuse conseguir instalar **ROS2** para aportar más **novedad** al **TFG**.

Buscando en la **documentación de ROS2** descubrí que no existía **ninguna versión de ROS2 compatible con 32bits**, entonces tocaba cambiar de sistema operativo a la Raspberry. Lo **fácil** era instalarle **Ubuntu**, pero de esa manera **perdería mucho rendimiento** ya que ese sistema operativo no está optimizado para rpi.

Siguiendo con la **documentación** de **ROS2 Foxy** y de **ROS2 Galactic** obtuve los siguientes **datos de compatibilidad** además de Ubuntu:

* **ROS2 Foxy:** Debian Linux - Buster (10) 64-bit
* **ROS2 Galactic:** Debian Linux - Bullseye (11) 64-bit

Sabemos que **Raspberry Pi OS está basado en Debian**, entonces eso parecían buenas noticias. Versión de Raspberry Pi OS de 64 bits (buster) no existía pero **la versión de 64 bits (bullseye) sí**, por lo tanto me lancé a instalar dicho sistema operativo y ROS2 Galactic.

### Raspberry Pi OS 64 bits (bullseye)

El primer problema que me encontré en este sistema operativo es que **la librería de PiCamera no es compatible todavía**, por lo tanto para probar nuestra aplicación tuve que usar **OpenCV** para leer los frames de la cámara.  
Realizando esta prueba me llevé **una gran sorpresa** y es que **la aplicación funcionaba a 25fps**, ¡el **doble** que en el otro SO!.

Ahora sí, intentando construir **ROS2 Galactic desde las fuentes** me topé con que algunos paquetes **no eran compatibles con la arquitectura de un procesador ARM** (arm64). Probé con **ROS** e igualmente tampoco fue posible.

Tras estas **malas noticias**, únicamente queda volver a la versión anterior de Raspberry Pi OS y seguir con **ROS Noetic**.