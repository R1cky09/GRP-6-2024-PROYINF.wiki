
![Modelo de dominio](https://github.com/R1cky09/GRP-6-2024-PROYINF/assets/93794058/ac85ff38-de80-48ea-87b0-b5103364f85d)







Elementos a incluir:

-Imagen Médica: Clase central que representa las imágenes obtenidas del sistema DICOM.
-Visualización: Define las diferentes formas en que se puede presentar una imagen (por ejemplo, cambio de contraste, imagen en negativo, uso de mapas de colores).
-Usuario: Representa los médicos que utilizan el sistema. Cada usuario puede tener preferencias personalizadas para la visualización de imágenes.
-Sesión de Diagnóstico: Asociada con un usuario y una serie de imágenes, esta clase representa una instancia de análisis diagnóstico.

Relaciones:

-Usuario a Sesión de Diagnóstico: Una relación uno a muchos, donde un usuario puede iniciar múltiples sesiones de diagnóstico.
-Sesión de Diagnóstico a Imagen Médica: Cada sesión incluirá varias imágenes que se analizarán y visualizarán.
-Imagen Médica a Visualización: Relación muchos a muchos, ya que una imagen puede ser visualizada de múltiples formas y una visualización puede aplicarse a múltiples imágenes.

Supuestos considerados:

Las imágenes médicas son de alta calidad y están en un formato estandarizado (DICOM), facilitando su procesamiento y visualización.
El sistema debe manejar una gran cantidad de datos y proporcionar respuestas en tiempo real para no interrumpir el flujo de trabajo médico.
Estos modelos proporcionan una base clara para la construcción y documentación del sistema, asegurando que todos los aspectos del problema y las soluciones propuestas estén adecuadamente representados y entendidos por todos los stakeholders.
