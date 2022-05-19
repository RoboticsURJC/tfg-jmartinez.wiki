## Semana 1 y 2 (04/05/2022 - 19/05/2022)

### Usando validación cruzada para generalizar los modelos

Hasta ahora lo que hacíamos es dividir el conjunto de datos en una proporción 80:20 (**80% datos de entrenamiento** y **20% datos de prueba**) y posteriormente entrenábamos ese 80% con uno de los algoritmos y los respectivos parámetros escogidos.

#### Ejemplo KNN
Si vamos a **entrenar con KNN** el principal objetivo es encontrar el **número de vecinos más óptimo (k)**. Nosotros lo que estábamos haciendo es **entrenar** nuestro modelo con diferentes valores de **k** y **estudiar** cual de ellos es el que ofrecía más **porcentaje de acierto**. Para ello **entrenábamos con el 80%** de los datos y probábamos el **rendimiento con el 20%** restante.

De este estudio obtuvimos que el **mejor resultado** fue con **k=3**, un **93% de acierto**. Podemos verlo [aquí](https://github.com/jmvega/tfg-jmartinez/wiki/Progreso-abril-2022#entrenamiento-con-knnpca).

Hasta aquí parece todo correcto, pero... **¿si probamos con nuevos datos ese acierto se seguirá manteniendo en 93%?**. La respuesta es que **NO**. 

Si queremos generalizar el resultado de nuestro algoritmo debemos probarlo con más datos nuevos, ¿pero cómo hacemos eso si no tenemos más datos?. Aquí entra en juego la validación cruzada K-Fold.

![](https://github.com/jmvega/tfg-jmartinez/blob/main/wiki/mayo2022/KFold_explanation.png)

Usando **KFold** lo que conseguiremos es usar **todos los datos como prueba** y **todos los datos como entrenamiento** al terminar todas las iteraciones. Viendo la imagen anterior podemos observar que el algoritmo **divide** el conjunto de datos en **4 partes iguales** (esto es totalmente personalizable y sería el valor **K** del algoritmo, lo que hace referencia a los **pliegues**) y en cada iteración el conjunto de **datos de prueba** va **"moviéndose"** a la derecha.

CONTINUARÁ...

### Paquete de ROS para detectar emociones funcionando en Raspberry Pi 4

(Explicar)
