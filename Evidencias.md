Esta sección recopila los principales acontecimientos del proceso de desarrollo, incluyendo experimentos, dificultades, ajustes y resultados obtenidos.

1. Exploración de los LED como sensores

Durante las primeras pruebas se evaluó la respuesta fotosensible de distintos LED convencionales.

Se identificó que los LED amarillos ofrecían una respuesta aprovechable para la detección de luz en las condiciones experimentales utilizadas.

Este hallazgo permitió establecer la base del proyecto sin necesidad de adquirir fotodiodos comerciales.

2. Desarrollo del circuito analógico

Se implementó una primera etapa de detección y amplificación utilizando transistores.

Las pruebas permitieron comprobar que la pequeña corriente generada por el LED sensor podía aprovecharse para controlar otro LED mediante etapas de amplificación.

Se observó que la respuesta del indicador era relativamente abrupta, aunque el circuito funciona mediante procesamiento analógico.

3. Implementación digital

Se incorporó una ESP32 para adquirir la señal del sensor y procesarla digitalmente.

La mayor impedancia de entrada del sistema de medición permitió aprovechar variaciones pequeñas de la señal sin exigir al sensor una corriente considerable.

Mediante PWM se obtuvo un control gradual del brillo del indicador.

4. Desarrollo del arreglo de sensores

Se implementaron dos LED amarillos sensores dispuestos consecutivamente.

A partir de sus lecturas se desarrolló un cálculo de posición relativa basado en la contribución de cada sensor a la señal total recibida.

Esto permitió construir una experiencia de estimación horizontal de una fuente luminosa.

5. Comunicación inalámbrica

Se integró Bluetooth clásico para transmitir los resultados de la ESP32 a un teléfono Android.

Durante las primeras pruebas se identificó una acumulación de datos anteriores en el búfer de recepción de la aplicación.

El problema se resolvió configurando correctamente el delimitador de los mensajes y modificando la recepción para conservar la lectura más reciente disponible.

6. Integración final

Se integraron los módulos electrónicos y la aplicación móvil en una experiencia interactiva que permite observar los fenómenos descritos y realizar pruebas directamente con la linterna del teléfono.

Se incorporarán fotografías y capturas de pantalla que documenten estas etapas