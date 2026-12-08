1. Problemática

En la formación inicial en electrónica, algunos conceptos relacionados con los semiconductores y la detección de luz pueden resultar difíciles de comprender sin una experiencia práctica que permita observarlos directamente.

Entre estos conceptos se encuentran la polarización inversa de una unión PN, la generación de fotocorriente, la amplificación de señales pequeñas y las diferencias entre el procesamiento analógico y digital.

Adicionalmente, el acceso a fotodiodos puede representar una dificultad en determinados contextos educativos, especialmente cuando no se encuentran disponibles en tiendas convencionales de componentes electrónicos.

El proyecto surge como una alternativa experimental de bajo costo que permite explorar estos principios utilizando LED amarillos convencionales como elementos fotosensibles. Aunque no reemplazan a los fotodiodos comerciales, permiten demostrar de manera accesible el principio físico de la detección de luz en una unión semiconductora.

2. Objetivos

Objetivo general

Desarrollar un módulo experimental interactivo que permita explorar el comportamiento de los LED como sensores de luz y comprender diferentes métodos de adquisición, amplificación y procesamiento de señales.

Objetivos específicos

Demostrar experimentalmente la capacidad de un LED convencional para generar una señal eléctrica ante la incidencia de luz.

Explorar el funcionamiento de una unión PN bajo polarización inversa.

Implementar un circuito analógico con transistores que permita amplificar y utilizar la señal obtenida del sensor.

Implementar una alternativa de adquisición y procesamiento digital mediante un microcontrolador ESP32.

Comparar el comportamiento de los métodos analógico y digital.

Construir un pequeño arreglo de dos sensores que permita estimar la posición horizontal de una fuente luminosa.

Desarrollar una aplicación móvil que permita visualizar los resultados transmitidos por Bluetooth.

3. Alcance

El proyecto está dirigido inicialmente a estudiantes de electrónica en etapas introductorias, especialmente aquellos que comienzan a estudiar semiconductores, circuitos analógicos, sensores y sistemas digitales.

Su alcance principal es educativo y demostrativo. No pretende sustituir instrumentos de medición profesionales ni reproducir las prestaciones de sistemas comerciales de fotodetección.

La implementación permite:

Detectar variaciones de luz mediante LED amarillos polarizados inversamente.

Comparar dos métodos de procesamiento de la señal.

Estimar la posición relativa de una fuente luminosa entre dos sensores.

Transmitir los resultados a un dispositivo Android.

La propuesta puede adaptarse y ampliarse para su utilización en otros espacios educativos o instituciones interesadas en experiencias prácticas de electrónica.

<html>
<body>
<!--StartFragment--><h3 data-pm-slice="1 1 []"><span>4. Ruta de desarrollo / Roadmap</span></h3><p><span>El proyecto se desarrolló mediante etapas experimentales sucesivas:</span></p>
Etapa | Actividad
-- | --
1. Exploración | Pruebas de sensibilidad fotosensible de diferentes LED.
2. Detección | Caracterización inicial de la señal producida por el LED amarillo.
3. Amplificación | Construcción de un circuito de detección con transistores.
4. Digitalización | Implementación de lectura analógica mediante ESP32.
5. Comparación | Integración de los indicadores analógico y digital.
6. Estimación espacial | Implementación de dos sensores y cálculo de posición relativa.
7. Comunicación | Transmisión inalámbrica de resultados mediante Bluetooth.
8. Interfaz | Desarrollo de la aplicación móvil en MIT App Inventor.
9. Integración | Ensamblaje, pruebas y elaboración de la experiencia interactiva.

<p><span>El desarrollo se realizó mediante experimentación y ajustes progresivos, por lo que las etapas representan la secuencia funcional del trabajo y no un cronograma de fechas exactas.</span></p><!--EndFragment-->
</body>
</html>

