En conjunto con la investigación de la herramienta Sonarqube, en conjunto a sus funcionalidades y características, se procede a realizar en su plataforma una prueba respecto al proyecto que se ha estado realizando e iterando desde el comienzo de este. En esta búsqueda, se pudieron encontrar diferentes problemáticas y situaciones a solucionar, las cuales se destacaron dos y se mencionarán en el siguiente inciso:

# Problemática 1:

La primera problemática describe lo siguiente: **Utilice únicamente valores de cadena simples**

![issue_1](https://raw.githubusercontent.com/R1cky09/GRP-6-2024-PROYINF/refs/heads/main/inspections/quality_issues_1.png)

### Recomendación

En síntesis, dentro de las recomendaciones destacan que, por ejemplo, con MongoDB, la inyección NoSQL puede surgir cuando los atacantes pueden inyectar objetos en la consulta en lugar de valores de cadena simples. Por ejemplo, al usar el objeto en un campo de una consulta, se devolverán todas las entradas donde el campo no esté vacío.{ $ne: "" }find

Algunos servidores de aplicaciones JavaScript habilitan una sintaxis "extendida" que serializa los parámetros de consulta de URL en objetos o matrices JavaScript. Esto permite a los atacantes controlar todos los campos de un objeto. En express.js, esta sintaxis "extendida" [está habilitada de forma predeterminada](https://expressjs.com/en/4x/api.html#express.urlencoded) .

Antes de utilizar cualquier valor no confiable en una consulta MongoDB, asegúrese de que sea una cadena simple y no un objeto JavaScript o una matriz. Sin embargo, en algunos casos, esto no será suficiente para proteger contra todos los ataques y se deberá aplicar una validación estricta.

Es por esto que, cuando se ejecute el código, se utilizan datos no confiables dentro de operadores de consulta como __$where__, __$accumulatoro__ , __$functiongeneralmente__ se producen vulnerabilidades de ejecución de código JavaScript. Por lo tanto, no se deben utilizar valores no confiables dentro de estos operadores de consulta a menos que estén correctamente validados.

### Solución

Abordaremos el problema de seguridad relacionado con la **inyección de consultas** en las solicitudes HTTP de la API. Para solucionar esto, implementaremos el middleware **express-validator**, que permite:

1. _Validar y Sanitizar Entradas de Usuario_: Aplicamos validaciones para asegurarnos de que los datos recibidos, como SOPInstanceUID, sean cadenas de texto válidas y estén libres de caracteres peligrosos. Esto reduce el riesgo de que datos maliciosos puedan manipular las consultas a la base de datos.

2. _Prevención de Inyección de Consultas_: Al sanitizar los valores antes de construir las consultas, evitamos posibles ataques de inyección, protegiendo la base de datos MongoDB de ser manipulada con operadores como $ne, $gt, etc.

3. _Mejora de la Calidad de Datos_: Al validar los datos antes de procesarlos, garantizamos que solo se manejen valores correctos y esperados, reduciendo posibles errores y aumentando la robustez del sistema.

# Problemática 2

Esta problemática aborda lo siguiente: **Los elementos DOM no interactivos no deberían tener un controlador interactivo**

![issue_2](https://raw.githubusercontent.com/R1cky09/GRP-6-2024-PROYINF/refs/heads/main/inspections/quality_issues_2.png)

### Recomendación

La forma más sencilla y recomendada es reemplazar los elementos no interactivos por elementos interactivos. Si por alguna razón no puede reemplazar el elemento no interactivo, puede agregarle un roleatributo interactivo y administrar manualmente sus controladores de eventos de teclado y el foco. Los roles interactivos comunes incluyen button, link, checkbox, menuitem, menuitemcheckbox, menuitemradio, option, radio, searchbox, switch, y textbox.

### Solución

Para resolver el problema relacionado con el uso de elementos interactivos no nativos, se implementaron las siguientes mejoras en el componente:

1. Soporte para Dispositivos Táctiles: Se añadieron eventos de toque (onTouchStart, onTouchMove, onTouchEnd) para manejar la interacción en pantallas 
táctiles, permitiendo que el visualizador funcione tanto en dispositivos móviles como en escritorio.

2. Accesibilidad Mejorada: Se utilizaron atributos de accesibilidad como role="button", tabIndex={0}, y aria-label para que el componente sea navegable mediante teclado y accesible para usuarios de lectores de pantalla. Esto asegura que cualquier persona, independientemente de sus capacidades, pueda interactuar con el visualizador.

3. Manejo de Interacción por Teclado: Se agregó el evento onKeyDown para permitir que el usuario pueda interactuar con el componente usando teclas como Enter o Espacio. Esto mejora la experiencia para usuarios que prefieren navegar con el teclado en lugar del ratón.
