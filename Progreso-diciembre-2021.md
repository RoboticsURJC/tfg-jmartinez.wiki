## Semana 1, 2, 3 y 4 (2/12/2021 - 23/12/2021)

* **Lecturas realizadas:**  
[Open Vision System for Low-Cost Robotics Education](https://github.com/jmvega/tfg-jmartinez/blob/main/aux/docs/2019-electronics-PiBotVision.pdf)  
Documentación OpenCV [Camera Calibration and 3D Reconstruction](https://docs.opencv.org/2.4/modules/calib3d/doc/camera_calibration_and_3d_reconstruction.html)

* **Objetivo:**
Obtener el punto 3D de un píxel de la imagen usando la hipótesis suelo.

### Trabajo realizado

#### Calibración de la picamera
Antes de ponernos manos a la obra debemos calibrar la cámara. Para ello usamos la técnica descrita en la [documentación](https://docs.opencv.org/2.4/modules/calib3d/doc/camera_calibration_and_3d_reconstruction.html) de OpenCV anteriormente mencionada.

He usado [PiCamCalibration](https://github.com/jmvega/tfg-jmartinez/blob/main/src/piCam3DVision/piCamCalibrator/PiCamCalibration.py) del repositorio [pibot-vision](https://gitlab.etsit.urjc.es/jmvega/pibot-vision) para realizar la calibración. Este programa nos devolverá la matriz K de parámetros intrínsecos

Para tomar las fotos del [chess_board](https://github.com/jmvega/tfg-jmartinez/tree/main/src/piCam3DVision/piCamCalibrator/chess_board) he creado un script simple [takePhotos.py](https://github.com/jmvega/tfg-jmartinez/blob/main/src/piCam3DVision/piCamCalibrator/takePhotos.py)

#### Creación del modelo de cámara
He creado una clase [PinholeCamera](https://github.com/jmvega/tfg-jmartinez/blob/main/src/piCam3DVision/piCamModel/PinholeCamera.py) inspirada en el código del repositorio nombrado anteriormente. Esta guardará la matriz K, matriz RT (rotación y traslación), resolución de la cámara y posición de la cámara en el mundo.

Tiene un método backproject(point2D) que recibe un pixel de la cámara y devuelve el punto3D en dónde se encuentra en el mundo. 