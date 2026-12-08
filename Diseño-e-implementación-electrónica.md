1. Simulaciones

Se realizaron simulaciones electrónicas mediante Falstad para estudiar el comportamiento de los circuitos de detección y amplificación.

Las simulaciones permitieron explorar las relaciones entre la señal del sensor, las etapas de transistores y la respuesta de los indicadores luminosos antes y durante la implementación física.

Se incorporarán las simulaciones correspondientes como evidencia complementaria del diseño.

2. Diseños y esquemas preliminares

Se incorporarán los esquemas y representaciones utilizados durante el desarrollo experimental, incluyendo las conexiones de los sensores, las etapas de transistores y la integración con el microcontrolador.

3. Diseño de PCB en KiCad

Se desarrolló el diseño electrónico y su correspondiente distribución de componentes y conexiones mediante KiCad.

Se dispone de los siguientes recursos:

Esquemático del circuito en PDF y PNG.

Diseño de distribución y ruteo de la PCB.

Representación tridimensional del diseño final.

La implementación física se mantiene modular. En particular, se considera conveniente utilizar un conector hembra tipo header para la conexión de la ESP32, evitando soldar directamente la placa de desarrollo y permitiendo retirarla o reutilizarla.

La alimentación puede realizarse mediante el conector USB de la propia ESP32, siempre que el diseño de la placa permita distribuir adecuadamente su alimentación a los circuitos externos y se respeten los límites de corriente y tensión de la placa.

4. Fabricación e implementación física

La fabricación de la PCB no forma parte de la implementación actualmente terminada. El diseño se conserva como una propuesta de integración futura.

Por el momento, los circuitos se encuentran implementados y probados mediante protoboard.

Se deja abierta la posibilidad de fabricar la PCB en una etapa posterior, una vez revisadas las necesidades de conexión, alimentación y distribución de componentes.