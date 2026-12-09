# Exploración de los LED como sensores

* Durante las primeras pruebas se evaluó la respuesta fotosensible de distintos LED convencionales.

* Se identificó que los LED amarillos ofrecían una respuesta aprovechable para la detección de luz, contrario a lo que ocurrió con LEDs de color azul, rojo, y en menor medida, el verde, cuyas fotocorrientes producidas por la incidencia de la luz de la linterna no era siquiera perceptible por el multímetro.

* Este hallazgo permitió establecer la base del proyecto sin necesidad de adquirir fotodiodos comerciales.

## Desarrollo del circuito analógico

* Se implementó una primera etapa de detección y amplificación utilizando transistores.

* Las pruebas permitieron comprobar que la pequeña corriente generada por el LED sensor podía aprovecharse para controlar otro LED mediante etapas de amplificación.

* Se observó que la respuesta del indicador era relativamente abrupta, aunque el circuito funciona mediante procesamiento analógico.

## Implementación digital

* Se incorporó una ESP32 para adquirir la señal del sensor y procesarla digitalmente.

* La mayor impedancia de entrada del sistema de medición permitió aprovechar variaciones pequeñas de la señal sin exigir al sensor una corriente considerable.

* Mediante PWM se obtuvo un control gradual del brillo del indicador.

## Desarrollo del arreglo de sensores

* Se implementaron dos LED amarillos sensores dispuestos consecutivamente.

* A partir de sus lecturas se desarrolló un cálculo de posición relativa basado en la contribución de cada sensor a la señal total recibida.

* Esto permitió construir una experiencia de estimación horizontal de una fuente luminosa.

## Integración final

Se integraron los módulos electrónicos y la aplicación móvil en una experiencia interactiva que permite observar los fenómenos descritos y realizar pruebas directamente con la linterna del teléfono.

Montaje del prototipo:

<img width="1600" height="500" alt="proto_1" src="https://github.com/user-attachments/assets/b3357d1f-7049-49b2-bb8c-d7d305c79889" />

Arreglo de LEDs polarizados inversamente:

<img width="1600" height="700" alt="proto_2" src="https://github.com/user-attachments/assets/9eb330a4-f6af-4013-96bd-84e62cc239ff" />
