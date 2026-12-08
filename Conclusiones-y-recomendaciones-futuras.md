1. Conclusiones

El desarrollo del Pequeño laboratorio de sensores LED permitió comprobar experimentalmente que los LED convencionales pueden utilizarse como elementos fotosensibles cuando se polarizan inversamente, generando señales eléctricas ante la incidencia de luz.

Se demostró que estas señales pueden aprovecharse mediante diferentes arquitecturas electrónicas. Por una parte, un circuito analógico con transistores permite amplificar la señal y controlar directamente una carga. Por otra, un microcontrolador puede adquirir pequeñas variaciones de tensión, procesarlas digitalmente y generar una nueva señal de salida mediante PWM.

La comparación permitió observar que una respuesta visual gradual no implica necesariamente un procesamiento analógico, así como una respuesta abrupta no significa que un circuito sea digital.

Asimismo, la implementación de dos sensores permitió explorar un principio básico de estimación espacial mediante la combinación de diferentes mediciones de luz.

Finalmente, la integración de Bluetooth y una aplicación móvil permitió ampliar la experiencia más allá del circuito físico, ofreciendo una interfaz para visualizar los resultados del procesamiento.

El proyecto demuestra que es posible construir una experiencia educativa de bajo costo utilizando componentes accesibles, sin necesidad de recurrir exclusivamente a sensores especializados.

2. Recomendaciones y trabajos futuros

Se identifican las siguientes posibilidades de ampliación:

Fabricar una PCB definitiva que facilite el montaje y la reutilización del proyecto.

Diseñar una estructura transparente que proteja los circuitos y permita observar sus componentes.

Mejorar la calibración de los sensores para compensar diferencias de sensibilidad y condiciones de iluminación ambiental.

Explorar arreglos con un mayor número de sensores para obtener estimaciones espaciales más precisas.

Ampliar la aplicación móvil mediante gráficas en tiempo real y registro de mediciones.

Incorporar pruebas comparativas con fotodiodos comerciales para estudiar las diferencias de sensibilidad y comportamiento.

3. Referentes y documentación consultada

Se incluirán las fuentes técnicas utilizadas durante el desarrollo, especialmente documentación relacionada con:

Funcionamiento de las uniones PN y polarización de diodos.

Detección de luz mediante fotodiodos y LED.

Funcionamiento y características del microcontrolador ESP32-WROOM-32.

Documentación de Arduino IDE y la biblioteca BluetoothSerial.

Documentación de MIT App Inventor y sus componentes de comunicación Bluetooth.

Documentación de Falstad y KiCad.

Las referencias bibliográficas específicas se completarán con los documentos y manuales efectivamente consultados durante el desarrollo.