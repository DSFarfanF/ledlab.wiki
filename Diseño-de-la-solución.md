1. Diagramas de caja negra

Pendiente de incorporar.

Se propone representar los dos módulos principales del proyecto:

Módulo de detección y comparación de procesamiento analógico y digital.

Módulo de estimación de posición mediante dos sensores y visualización móvil.

2. Diagramas tecnológicos

Pendiente de incorporar.

Se incluirán los esquemas de interconexión entre sensores, transistores, microcontrolador, indicadores luminosos y dispositivo móvil.

3. Diagrama de flujo general del proyecto

El funcionamiento desde el punto de vista del usuario se divide en dos experiencias.

Primera experiencia: detección y procesamiento de luz

El usuario activa la linterna de su teléfono.

Acerca la fuente luminosa al LED amarillo frontal.

Observa la respuesta de los dos LED indicadores.

La guía explica que uno está controlado por un circuito analógico con transistores y el otro por un sistema digital basado en ESP32.

El usuario puede comparar las respuestas y comprender las diferencias entre ambos métodos.

Segunda experiencia: estimación de posición

El usuario identifica los dos LED amarillos dispuestos uno junto al otro.

Acerca la linterna al arreglo de sensores.

Desplaza la fuente luminosa desde un sensor hacia el otro.

Cada sensor genera una señal proporcional a la luz que recibe.

La ESP32 adquiere ambas señales y calcula una posición relativa.

El resultado se transmite mediante Bluetooth al teléfono.

La aplicación móvil presenta la posición estimada y permite observar el desplazamiento de la fuente luminosa.

4. Impacto ambiental y acciones de mitigación

El impacto ambiental directo del proyecto es reducido debido a su escala, bajo consumo energético y utilización de componentes electrónicos de pequeña potencia.

Sin embargo, como cualquier desarrollo electrónico, implica el uso de materiales, componentes y dispositivos cuya fabricación y disposición final tienen un impacto ambiental.

Se consideran las siguientes acciones de mitigación:

Priorizar la reutilización de componentes electrónicos y protoboards durante las pruebas.

Evitar reemplazar componentes funcionales sin necesidad.

Utilizar fuentes de alimentación de bajo voltaje y consumo reducido.

Minimizar los residuos derivados de las sucesivas etapas de experimentación.

Disponer adecuadamente los componentes electrónicos que dejen de ser funcionales, evitando desecharlos junto con los residuos domésticos convencionales.

El carácter modular y experimental del proyecto facilita la reparación, modificación y reutilización de sus componentes.