![](https://github.com/jmvega/tfg-jmartinez/blob/main/wiki/diciembre2021/portada.png)

## Semana 1, 2, 3 y 4 (2/12/2021 - 23/12/2021)

* **Lecturas realizadas:**  
[Open Vision System for Low-Cost Robotics Education](https://github.com/jmvega/tfg-jmartinez/blob/main/aux/docs/2019-electronics-PiBotVision.pdf)  
Documentación OpenCV [Camera Calibration and 3D Reconstruction](https://docs.opencv.org/2.4/modules/calib3d/doc/camera_calibration_and_3d_reconstruction.html)

* **Objetivo:**
Obtener el punto 3D de un píxel de la imagen usando la hipótesis suelo.

### Trabajo realizado

#### Calibración de la picamera
Antes de ponernos manos a la obra debemos calibrar la cámara. Para ello usamos la técnica descrita en la [documentación](https://docs.opencv.org/2.4/modules/calib3d/doc/camera_calibration_and_3d_reconstruction.html) de OpenCV anteriormente mencionada.

He usado [PiCamCalibration](https://github.com/jmvega/tfg-jmartinez/tree/main/src/tests_and_researchs/piCam3DVision/piCamCalibrator/PiCamCalibration.py) del repositorio [pibot-vision](https://gitlab.etsit.urjc.es/jmvega/pibot-vision) para realizar la calibración. Este programa nos devolverá la matriz K de parámetros intrínsecos

Para tomar las fotos del [chess_board](https://github.com/jmvega/tfg-jmartinez/tree/main/src/tests_and_researchs/piCam3DVision/piCamCalibrator/chess_board) he creado un script simple [takePhotos.py](https://github.com/jmvega/tfg-jmartinez/tree/main/src/tests_and_researchs/piCam3DVision/piCamCalibrator/takePhotos.py)

#### Creación del modelo de cámara
He creado una clase [PinholeCamera](https://github.com/jmvega/tfg-jmartinez/tree/main/src/tests_and_researchs/piCam3DVision/piCamModel/PinholeCamera.py) inspirada en el código del repositorio nombrado anteriormente. Esta guardará la matriz K, matriz RT (rotación y traslación), resolución de la cámara y posición de la cámara en el mundo.

Tiene un método backproject(point2D) que recibe un pixel de la cámara y devuelve el punto3D en dónde se encuentra en el mundo. 

## Semana 5 (23/12/2021 - 30/12/2021)

Busco cuál es la mejor versión de ROS que pueda llegar a funcionar en una Raspberry Pi 4 con Raspberry Pi OS.

* **micro-ros:** encontré primeramente esta versión de ROS para microcontroladores, pero investigando que hardware está soportado descubrí que sólo lo soporta la Raspberry Pi Pico RP2040 (dentro de la familia Raspberry).

* **ROS Noetic:** viendo que micro-ros no era posible, decidí irme a la última versión de ROS normal. Esta versión se puede instalar usando Ubuntu en nuestra Raspberry, pero es un sistema operativo que no está preparado para procesadores ARM y por lo tanto iba a funcionar más lento. Mirando en la página oficial de ROS vi que tenían una versión de ROS Noetic para Debian Buster y como Raspberry Pi OS está basado en Debian Buster pues decidí intentar instalarlo. No he conseguido instalarlo desde paquetes (no sé por qué) así que opté por la solución de compilar todos los fuentes a mano tal como detallo en esta [receta](https://github.com/jmvega/tfg-jmartinez/blob/main/recetas/InstalacionROSNoeticRaspberry.txt).

Una vez con ROS instalado decidí probar la Raspberry Pi Camera Module V2 con ROS, para ello usé [raspicam-node](https://github.com/UbiquityRobotics/raspicam_node) y conseguí que me compilara instalando estas [dependencias y paquetes](https://github.com/jmvega/tfg-jmartinez/blob/main/recetas/RaspiCamNodeDependencies.txt).

Sin embargo no conseguí compilar el paquete de rviz en la Raspberry, aún así ejecuté rviz en un ordenador portátil y leí los datos del topic de la cámara a través de la red.

![](https://github.com/jmvega/tfg-jmartinez/blob/main/wiki/diciembre2021/ejecucion_raspicam_node.png)
