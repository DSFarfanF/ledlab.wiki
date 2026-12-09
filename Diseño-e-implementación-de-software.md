El proyecto utiliza dos entornos de desarrollo: Arduino IDE para la programación de la ESP32 y MIT App Inventor para la aplicación móvil.

# Software de la ESP32:

El programa de la ESP32 realiza las tareas de adquisición de señales, procesamiento y comunicación.

Sus funciones principales son:

* Leer las señales analógicas procedentes de los dos LED sensores.

* Procesar las lecturas para estimar la posición relativa de la fuente luminosa.

* Generar una señal PWM para controlar la intensidad del LED indicador.

* Transmitir los resultados calculados mediante Bluetooth clásico.

El procesamiento se realiza localmente en la ESP32, por lo que la adquisición de datos y el control del indicador no dependen de la conexión con el teléfono.

Enlace: https://github.com/DSFarfanF/ledlab/blob/main/ledlab_esp32/ledlab_esp32.ino

# Software de la aplicación móvil:

* La aplicación fue desarrollada mediante MIT App Inventor para dispositivos Android.

* Su función principal es proporcionar la guía del laboratorio, brindar instrucciones al usaurio sobre el uso del dispositivo y establecer una conexión Bluetooth con la ESP32, recibir los datos enviados por el microcontrolador y presentarlos gráficamente al usuario.

* La aplicación utiliza los componentes BluetoothClient y Clock para gestionar la recepción periódica de datos.

* Para evitar retrasos visuales producidos por la acumulación de mensajes en el búfer de recepción, se implementó una lógica que descarta las lecturas anteriores y conserva el dato más reciente disponible.

## Bloques:

Modificaciones de la Interfaz gráfica al llevar la conexión Bluethoot:

<img width="841" height="572" alt="image" src="https://github.com/user-attachments/assets/7720db1a-3d06-43f3-9e81-c3804bc091b9" />

Configuración inicial: intervalo del loop principal, interfaz y caracter delimitador: 

<img width="447" height="288" alt="image" src="https://github.com/user-attachments/assets/3c4c7b5b-6cda-4dc7-b7f2-8462814ee4df" />

Loop principal: movimiento del cursor y recepción iterativa de bytes:

<img width="1020" height="667" alt="image" src="https://github.com/user-attachments/assets/2293c9b1-f5d1-4418-99b9-74e15feedf46" />

Presentación de la guía:

<img width="457" height="703" alt="image" src="https://github.com/user-attachments/assets/9b30315c-3310-40bd-beb8-bb88726e38de" />

# Interacción entre interfaces

* La comunicación entre la ESP32 y el teléfono se realiza mediante Bluetooth clásico, utilizando un intercambio de datos seriales inalámbrico.

* La ESP32 transmite las posiciones calculadas como valores numéricos delimitados por saltos de línea. La aplicación interpreta los datos recibidos y actualiza la información presentada en pantalla.

* La conexión permite separar las tareas de adquisición y procesamiento electrónico de las tareas de presentación visual.

# Códigos y plataformas utilizadas

* Arduino IDE: programación y carga del firmware de la ESP32.

* BluetoothSerial: comunicación Bluetooth clásico desde la ESP32.

* MIT App Inventor: desarrollo de la aplicación móvil Android.

* Falstad: simulación de circuitos electrónicos.

* KiCad: diseño esquemático y de PCB.
