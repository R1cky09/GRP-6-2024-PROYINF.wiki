En base a lo desarrollado en los Hitos 2 y 3, podemos desglosar y evaluar lo siguiente:

# Historia de Usuario 5 (HU005: Sistema de Login)
La Historia de Usuario 5, que corresponde al sistema de login, cumple en su totalidad con los requisitos establecidos hasta el Hito 3. Las pruebas unitarias realizadas validaron su correcto funcionamiento, garantizando que los casos más comunes de inicio de sesión y manejo de credenciales fueron cubiertos.

## Decisiones de diseño:
Optamos por utilizar una base de datos no relacional debido a la flexibilidad que este tipo de sistemas proporciona para agregar nuevos parámetros o realizar cambios en el esquema sin interrumpir el flujo del servicio. El sistema de creación y verificación de usuarios se desarrolló a través de un formulario en el frontend, el cual transmite los datos al backend, donde se almacenan en la colección de usuarios de la base de datos.

## Posibles mejoras:
Aunque esta historia de usuario cumple con los requisitos iniciales, hemos identificado áreas en las que se podría optimizar, como la implementación de medidas adicionales de seguridad o la mejora en la gestión de sesiones. Estas mejoras buscarán proporcionar un sistema más robusto y confiable, con un enfoque en satisfacer aún más las expectativas del cliente.

# Historia de Usuario 6 (HU006: Zoom Dinámico)
La Historia de Usuario 6, relacionada con la funcionalidad de zoom dinámico, también cumple con lo propuesto en los hitos previos. Sin embargo, creemos que es necesario realizar iteraciones adicionales sobre esta funcionalidad, ya que el diseño actual es básico en comparación con las expectativas del cliente.

## Decisiones de diseño:
Se implementaron botones o sliders de zoom en el frontend, permitiendo así la interacción directa del usuario sin sobrecargar el manejo de datos en el backend. Esta decisión se tomó para mantener el procesamiento en el frontend, lo que reduce el uso de recursos en el servidor y mejora la experiencia del usuario.

## Posibles mejoras:
A pesar de cumplir con los requisitos básicos, el diseño aún puede refinarse para mejorar la experiencia del usuario. Entre las mejoras sugeridas, se podrían incorporar nuevas opciones de interacción con el zoom, una interfaz más intuitiva.

# Modificaciones y _Rationale_:

HU005: Se ha propuesto una optimización en la seguridad y gestión de sesiones del sistema de login. El rationale detrás de esta modificación es mejorar la robustez del sistema ante posibles amenazas de seguridad, además de ofrecer una experiencia más segura para el usuario final.

HU006: La iteración propuesta busca mejorar la usabilidad de la función de zoom, haciendo que la interacción sea más intuitiva y adecuada a las expectativas del cliente. El rationale para esta mejora radica en ofrecer un diseño que no solo cumpla con los requisitos técnicos, sino que también brinde una experiencia de usuario más fluida y moderna.