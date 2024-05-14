* **Actor principal identificado**: Para este contexto, el **médico** es la persona principal dentro de este entorno, ya que tiene la posibilidad completa de utilizar el programa tanto para seleccionar los archivos DICOM, navegar por el programa y modificar los tonos de colores de las imágenes (cambio de contraste, imagen en negativo o tipos de mapas de colores). Este individuo es considerado el actor relevante porque bajo este las funcionalidades se llevan a cabo, tanto a nivel de software en su utilización externa como interna, como a nivel de negocio abarcando las necesidades del cliente y en el contexto en el que se quiere trabajar.

* **Escenario relevante**: Dentro del contexto de negocio se logra cumplir una de las aristas del cliente, que trata acerca de levantar una herramienta que modifica los colores de las imágenes obtenidas provenientes del archivo DICOM. Si se quiere considerar un evento relevante que ayude al negocio en conjunto a lo solicitado por el cliente, se puede hablar acerca de la finalidad de la herramienta, la cual entrega una visualización de imágenes que puedan ser modificadas en base a parámetros que cambien la paleta de colores de la ilustración original. Gracias a esta finalidad, el médico (solo o en conjunto a sus ayudantes) puede tomar decisiones y algunas conclusiones en base a lo visto en el programa, logrando así que el especialista realice el mejor trabajo posible dentro de los alcances de la herramienta.

* Implementar MVC en:

**1. Diagrama de secuencia** [H1](https://github.com/R1cky09/GRP-6-2024-PROYINF/wiki/Diagramas-de-secuencia):

Modelo: El modelo representa los archivos DICOM y la lógica que aplica para cargar, verificar y analizar los archivos. Por el lado de las clases debe existir una que plasme archivos DICOM, mientras que por el lado de los métodos tienen que existir funcionalidades que carguen y verifiquen archivos.

Vista: Una vista que entregue un apartado para cargar los archivos DICOM y que las imágenes dentro de estos puedan ser visualizadas. Es por esto que se deben levantar interfaces de usuario que dejen cargar archivos y que, como se mencionó anteriormente, se muestren las imágenes. Así, este también se va actualizando a medida que los datos internos cambian.

Controlador: El encargado recibe la carga de archivos y realiza las verificaciones necesarias para garantizar el correcto uso de la herramienta y la presentación de resultados. Para lograr esto, es fundamental contar con métodos que capturen estas interacciones del usuario y permitan el funcionamiento adecuado de las funcionalidades internas. Además, este controlador facilita la interacción del médico con el sistema al proporcionar los métodos necesarios para este fin.

**2. Diagrama de secuencia** [H2](https://github.com/R1cky09/GRP-6-2024-PROYINF/wiki/Diagramas-de-secuencia):

Modelo: La idea es que el modelo represente clases como; la imagen, el médico, el ayudante y la consulta, donde en esta última puede ir la información del paciente que lo hace distinguir en el procedimiento. El modelo al manejar la lógica de los datos, mediante el formato CRUD va gestionando las consultas y las imágenes.

Vista: La vista levanta las interfaces para el usuario, el cual corresponde al médico y al ayudante para este caso en particular. Esto ayuda a que se puedan ver los cambios a las imágenes junto al tipo de color que se quiere observar y solicitar los cambios.

Controlador: El controlador maneja los métodos que tengan las solicitudes relacionadas a la gestión de imágenes, es decir, a cualquier cambio que se haga en conjunto con la vista y el modelo.

**3. Diagrama de secuencia** [H3](https://github.com/R1cky09/GRP-6-2024-PROYINF/wiki/Diagramas-de-secuencia):

Modelo: El modelo para este diagrama no tiene un trabajo específico, pero si debe incluir componentes y métodos para evaluar las necesidades del usuario y ofrecer funcionalidades relevantes para un médico y los ayudantes, trabajando con todo tipo de datos que aporten a una funcionalidad intuitiva.

Vista: En este diagrama lo primordial es la vista, ya que se prioriza que existan funcionalidades intuitivas y guías visuales e instrucciones, y dado esto que se deben levantar interfaces de usuario que cumplan con estos requerimientos. Para esto, se pueden levantar imágenes, listado de instrucciones, mensajes, entre otros aspectos.

Controlador: Para este apartado no se puede especificar en la funcionalidad, debido a que la historia de usuario respectiva no busca especificar un requerimiento si no una buena práctica de eficacia y optimización. Es importante recalcar igualmente que este sigue gestionando las interacciones del usuario y siendo el intermediario entre el modelo y la vista.