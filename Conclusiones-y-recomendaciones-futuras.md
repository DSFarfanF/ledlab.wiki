# Conclusiones

El desarrollo del Pequeño laboratorio de sensores LED permitió comprobar experimentalmente que los LED convencionales pueden utilizarse como elementos fotosensibles cuando se polarizan inversamente, generando señales eléctricas ante la incidencia de luz.

Se demostró que estas señales pueden aprovecharse mediante diferentes arquitecturas electrónicas. Por una parte, un circuito analógico con transistores permite amplificar la señal y controlar directamente una carga. Por otra, un microcontrolador puede adquirir pequeñas variaciones de tensión, procesarlas digitalmente y generar una nueva señal de salida mediante PWM.

La comparación permitió observar que una respuesta visual gradual no implica necesariamente un procesamiento analógico, así como una respuesta abrupta no significa que un circuito sea digital.

Asimismo, la implementación de dos sensores permitió explorar un principio básico de estimación espacial mediante la combinación de diferentes mediciones de luz.

Finalmente, la integración de Bluetooth y una aplicación móvil permitió ampliar la experiencia más allá del circuito físico, ofreciendo una interfaz para visualizar los resultados del procesamiento.

El proyecto demuestra que es posible construir una experiencia educativa de bajo costo utilizando componentes accesibles, sin necesidad de recurrir exclusivamente a sensores especializados.

# Recomendaciones y trabajos futuros

Se identifican las siguientes posibilidades de ampliación:

Reevaluar la posibilidad de fabricar una PCB definitiva que, si bien puede facilitar la reutilización del proyecto, también puede limitar la posibildad
educativa de realizar manualmente el monajte en una protoboard como ejercicio adicional.

Diseñar, de ser el caso, una carcasa transparente que proteja los circuitos y permita observar sus componentes.

Mejorar la calibración de los sensores para compensar diferencias de sensibilidad y condiciones de iluminación ambiental.

Explorar arreglos con un mayor número de sensores para obtener estimaciones espaciales más precisas.

Ampliar la aplicación móvil mediante gráficas en tiempo real y registro de mediciones.

Incorporar pruebas comparativas con fotodiodos comerciales para estudiar las diferencias de sensibilidad y comportamiento.

Mejorar el diseño de la PCB para evitar que las rutas se crucen y afecten al funcionamiento del circuito.

# Referentes y documentación consultada

Funcionamiento de las uniones PN y polarización de diodos:

https://en.wikipedia.org/wiki/P%E2%80%93n_junction

Detección de luz mediante fotodiodos y LED:

https://www.youtube.com/watch?v=lp-CBikEtSk

Setup de una ESP32 en Arduino IDE:

https://randomnerdtutorials.com/installing-the-esp32-board-in-arduino-ide-windows-instructions/

Documentación de MIT App Inventor y sus componentes de comunicación Bluetooth:

https://appinventor.mit.edu/explore/library

Tutorial de KiCad:

https://liascript.github.io/course/?https://raw.githubusercontent.com/johnnycubides/taller-ing-electronical-UNAL/main/README.md#8