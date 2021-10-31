## Introducción
Recorriendo la página oficial de [TensorFlow](https://www.tensorflow.org/?hl=es-419) me topé con una sección de [demos y tutoriales](https://www.tensorflow.org/lite/tutorials?hl=es-419) para todas las plataformas muy completa. Me llamó la atención el tutorial de [reconocimiento de gestos](https://blog.tensorflow.org/2019/11/how-to-get-started-with-machine.html?hl=es-419) y aproveché que tenía ese Arduino en casa para llevarlo a cabo. En está página de la wiki explicaré lo que he hecho en el tutorial y enseñaré mis resultados. Podéis encontrar en este [paquete](https://github.com/jmvega/tfg-jmartinez/tree/main/src/reconocimiento_gestos_arduino) todo el código que usé y por lo tanto probarlo vosotros mismos con el modelo que ya entrené previamente.

## Procedimiento
### Paso 1. Visualización de los datos del sensor de Arduino
Antes de todo, para asegurarme de que el acelerómetro de nuestro Arduino funcionaba visualicé los datos usando el Serial Plotter del IDE de Arduino mientras lo agitaba. Para ello usé el fichero [IMU_Capture.ino](https://github.com/arduino/ArduinoTensorFlowLiteTutorials/blob/master/GestureToEmoji/ArduinoSketches/IMU_Capture/IMU_Capture.ino) del tutorial.

![](https://github.com/jmvega/tfg-jmartinez/blob/main/wiki/octubre2021/reconocimiento_gestos_arduino/visualizacion_datos_acelerometro.gif)

### Paso 2. Captura de datos de entrenamiento
Para capturar los datos de entrenamiento usé el Serial Monitor del IDE de Arduino, ejecutando el fichero mencionado anteriormente realizaba el gesto deseado y los datos del movimiento me salían por pantalla en el Serial Monitor. Realicé el movimient varias veces para recopilar la mayor cantidad de datos posible y después lo pegaba todo en un fichero .csv. Los dos ficheros de datos que generé son [punch.csv](https://github.com/jmvega/tfg-jmartinez/blob/main/src/reconocimiento_gestos_arduino/training_data/punch.csv) (puñetazo) y [flex.csv](https://github.com/jmvega/tfg-jmartinez/blob/main/src/reconocimiento_gestos_arduino/training_data/flex.csv) (flexión de brazo).

![](https://github.com/jmvega/tfg-jmartinez/blob/main/wiki/octubre2021/reconocimiento_gestos_arduino/punch_training.gif)


Continuará...

