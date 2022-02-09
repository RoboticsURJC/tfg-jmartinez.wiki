![](https://github.com/jmvega/tfg-jmartinez/blob/main/wiki/febrero2022/portada.png)

## Semana 1 (2/02/2022 - 9/02/2022)

**Objetivo:** buscar y analizar que algoritmos de reconocimiento de puntos faciales son más rápidos y eficientes en una Raspberry Pi 4.

### Librería dlib
Esta librería contiene un **detector de puntos faciales** preentrenado capaz de detectar **68 puntos** de referencia.

El procedimiento se divide en dos fases:
* **Detección de la cara** (HOG + Linear SVM o MMOD CNN)
* **Detección de los puntos de referencia** (Árboles de regresión, más info [aquí](http://kth.diva-portal.org/smash/get/diva2:713097/FULLTEXT01))

A continuación realizaré unos test para comprobar el **rendimiento** de este algoritmo en nuestra **Raspberry Pi 4**. Para ello programaré unos scripts en los que ejecutaré el algoritmo y calcularé la **media de FPS** para mostrarlo por pantalla en tiempo de ejecución. A su vez, si el script se ejecuta con el flag **--savefps** de la siguiente manera, se guardarán los datos de FPS en un fichero .csv durante el tiempo indicado en el segundo argumento.
```
test.py --savefps 20
```
Un ejemplo de fichero es [fps_dlib_basic.csv](https://github.com/jmvega/tfg-jmartinez/blob/main/src/facialLandmarkTests/dataFPS/dlibTest/fps_dlib_basic.csv), como podemos ver los datos se guardan de la forma: **fps_average, execution_time**

Además he creado un script [plotData.py](https://github.com/jmvega/tfg-jmartinez/blob/main/src/facialLandmarkTests/dlibTest/plotData.py) que dibuja los datos de estos ficheros .csv en una gráfica, de esta manera podremos comparar el rendimiento de los distintos test.

El script recibe como argumento los **ficheros .csv a plottear** (mínimo 1)
```
plotData.py file1.csv [file2.csv ...]
```

Sin agregar nada de **carga computacional**, sólo mostrando la imagen recibida de la picamera por pantalla usando opencv, obtenemos una media de **100fps**. Por lo tanto partimos desde esa cifra y estudiaremos ahora **cuánto perdemos**.

![](https://github.com/jmvega/tfg-jmartinez/blob/main/wiki/febrero2022/fpsBasic.png)

#### Test 1
El código de este test se puede encontrar en [test1.py](https://github.com/jmvega/tfg-jmartinez/blob/main/src/facialLandmarkTests/dlibTest/test1.py)

Aquí realizaré una **prueba general** utilizando **dlib** tal como se recomienda, usando el **detector de caras incorporado** y el **detector de puntos faciales incorporado**. Como detector de caras dlib te da a escoger entre uno de los siguientes métodos:

* **HOG + Linear SVM:** dlib.get_frontal_face_detector()
* **MMOD CNN:** dlib.cnn_face_detection_model_v1(modelPath)

Yo escogeré el **primero** de los dos porque es el más **eficiente computacionalmente** (aunque sea menos preciso). Y por último usamos dlib.shape_predictor(modelPath) como detector de puntos faciales.

Si ejecutamos lo mencionado anteriormente obtenemos una media de **8fps**.

![](https://github.com/jmvega/tfg-jmartinez/blob/main/wiki/febrero2022/fpsDlibBasic.png)

![](https://github.com/jmvega/tfg-jmartinez/blob/main/wiki/febrero2022/fpsDlibBasicExe.png)

Partir desde este punto para seguir desarrollando nuestro detector de expresiones me parecía **desastroso** porque ya no conseguíamos que esto corriera en tiempo real, entonces intenté mejorar su desempeño.

#### Test 2

El código de este test se puede encontrar en [test2.py](https://github.com/jmvega/tfg-jmartinez/blob/main/src/facialLandmarkTests/dlibTest/test2.py)

Estudiando qué es lo que **relentizaba** el funcionamiento del test1, descubrí que era el **detector de caras de dlib**. El detector de puntos faciales apenas merbaba el rendimiento del programa. Por lo tanto decidí cambiar dicho detector de caras por otro más rápido, el que viene incorporado en **OpenCv ([Haar cascades](https://www.cs.cmu.edu/~efros/courses/LBMV07/Papers/viola-cvpr-01.pdf))**

Haciendo este cambio en el script ya conseguí un rendimiento de **30fps de media**.

![](https://github.com/jmvega/tfg-jmartinez/blob/main/wiki/febrero2022/fpsDlibCascade1.png)

![](https://github.com/jmvega/tfg-jmartinez/blob/main/wiki/febrero2022/fpsDlibCascade1Exe.png)

#### Test 3

El código de este test se puede encontrar en [test3.py](https://github.com/jmvega/tfg-jmartinez/blob/main/src/facialLandmarkTests/dlibTest/test3.py)

Jugando con los **parámetros de la función detectMultiScale()** del detector de caras de OpenCv me di cuenta de que podía mejorar todavía más el rendimiento de nuestra aplicación. Cambiando el **scaleFactor** de **1.05** a **1.2** conseguí **multiplicar por 2 el rendimiento**, obteniendo una **media de 60fps**. Además se detectaban menos **falsos positivos**.

![](https://github.com/jmvega/tfg-jmartinez/blob/main/wiki/febrero2022/fpsDlibCascade2.png)

![](https://github.com/jmvega/tfg-jmartinez/blob/main/wiki/febrero2022/fpsDlibCascade2Exe.png)
