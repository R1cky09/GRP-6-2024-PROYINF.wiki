En base a la lectura sobre el artículo _“Toward Agile Architecture Insights from 15 Years of ATAM Data [Bellomo et al. IEEE SW 2015]”_ para revisar **ATAM** (Método de Análisis de Trade-offs de Arquitectura) y atributos de calidad asociados a los mayores **concerns** de los clientes/usuarios.

Previo a la identificación de ciertos conceptos insertos y aplicados en el presente proyecto, se definirán los siguientes con el fin de un entendimiento global sobre el tema y bajo que términos se desarrollará y aplicará lo solicitado en el hito, los cuales son los siguientes:

# Conceptos

* ATAM (Método de Análisis de Compromisos de Arquitectura): Este tipo de técnicas ayuda a los desarrolladores a analizar arquitecturas de software y sus sistemas, con el fin de obtener y realizar metas de calidad en ciertos tópicos del sistema, siendo estos no necesariamente solo software. Esta técnica se lleva a cabo mediante dos fases generalmente; la primera, se obtiene información sobre la arquitectura del equipo, analizando escenarios y sus atributos frente a lo que busca el proyecto, enfocándose en el requerimiento o solicitud del Stakeholder; mientras que la segunda fase consta de recoger las necesidades de estas últimas entidades. Así mismo, esta técnica ayuda a priorizar y asignar atributos de calidad durante el ciclo de vida incremental del proyecto.

* Concern: Este concepto hace referencia a aspectos específicos del sistema que son vitales para el sector de los Stakeholders, aspectos considerados tanto para el diseño como para el desarrollo del software, siendo estos tanto como requisitos funcionales y no funcionales. En el caso del artículo, se destacan como ejemplos definiciones como la modificalidad, rendimiento, disponibilidad, interoperabilidad y desplegabilidad, para así tener un sistema eficientes, fiable y fácil de manejar y mantener.

* Trade - Off: Se refiere a la búsqueda de hacer un compromiso entre los atributos de calidad del sistema que no puedan ser optimizados simultáneamente y que pueden estar en conflicto entre si. En el artículo, se mencionan varios atributos de calidad mencionados anteriormente, donde cada uno de estos atributos puede requerir compromisos. Para dar un ejemplo, mejorar la disponibilidad puede requerir redundancia, lo que podría aumentar la complejidad, pero haría reducir la modificabilidad.


Dado estos conceptos y lo mostrado en el texto, es posible identificar lo solicitado:

# Concerns

Dentro de los concerns específicos y que mas recalca el texto, se destacan, **identifican y explican** los siguientes hablando del contexto del cliente y el presente proyecto:

* Ease of operation: Se identifica un **manejo simple de uso** como una arista importante a considerar, arista que se liga directamente a la usabilidad como atributo de cualidad. Es importante mencionar esta arista, ya que busca una rapidez y una eficiencia en el funcionamiento del programa, siendo generalmente intuitivo y que lo que se requiera no sea tan rebuscado, necesidades que van ligadas a las solicitudes del cliente. En lo que respecta a las decisiones de arquitectura, este concern influye en la misma al requerir interfaces de usuario intuitivas y eficientes, donde la arquitectura debe soportar un diseño que minimice la complejidad operativa.

* Preventing faults: Concern identificado como **prevención a fallas** del atributo de disponibilidad. Principalmente, el cliente manifestaba expresamente que, en el contexto de la imagenología médica y el informe radiológico, la apreciación subjetiva de la imagen puede ser susceptible a ciertos errores y fallos por parte del ojo humano. Es por esto que se añade este concern, para especificar que en nuestro proyecto se contempla este requisito, mostrando las imágenes directamente de manera digital, teniendo mucha mas precisión y evitando tener limitaciones. Esta decisión aborda principalmente en lo que se define este concern, en levantar situaciones y desarrollar el software con el fin de prever fallas y que exista el menor error posible, donde tanto el requerimiento del cliente como el software desarrollado, están hechos para que haya la menor falla posible. Se asegura la continuidad del servicio y la integridad de los datos, especialmente en contextos críticos como la imagenología médica.

* Configurability and composability: Concern identificado como **configurabilidad y componibilidad** del atributo de modificabilidad, que va ligado directamente al requerimiento de imágenes y su modificación de características para el brillo, contraste, negatividad, entre otros. Estos aspectos, ligado al requerimiento del cliente y lo implementado, son cruciales para mantener la flexibilidad y adaptabilidad del software a lo largo del tiempo, ajustando las configuraciones en el software mismo y reutilizar estas en el funcionamiento y se integre eficientemente. En base a este contexto, la decisión está basada en que la arquitectura debe permitir la fácil configuración y composición de componentes, facilitando la adaptación y evolución del sistema, algo que va directamente de la mano con la modificación de las imágenes DICOM.

# Diseño sobre los requisitos de cada Concern

* Ease of Operation: Tener interfaces de usuario intuitivas y eficientes y que su diseño tenga la arquitectura, que debe soportar un diseño que minimice la complejidad operativa, permitiendo una navegación fácil y rápida. Esto se logra mediante la implementación de interfaces de usuario claras y directas, con accesos rápidos a las funciones más utilizadas.

* Preventing Faults: Se implementan mecanismos de detección y corrección de errores, así como redundancias y backups para asegurar la continuidad del servicio. En el contexto de la imagenología médica, esto cumple una de las necesidades del cliente expuestas anteriormente, cumpliendo y solventandola al completo, con imágenes bien definidas digitalmente.

* Configurability and Composability: Flexibilidad y adaptabilidad del software. La arquitectura debe permitir la fácil configuración y composición de componentes. Esto se logra mediante el uso de módulos y componentes reutilizables que pueden ser fácilmente configurados y adaptados a nuevas necesidades sin requerir cambios significativos en el código base.

 