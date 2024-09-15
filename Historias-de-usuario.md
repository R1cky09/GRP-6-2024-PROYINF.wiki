## Historias de Usuario Adicionales

### 1. HU001 - Cambio de brillo
- **Descripción**: _Como_ usuario, _quiero_ ajustar el brillo de la imagen médica _para_ mejorar la visibilidad de ciertos detalles.
- **Criterios de aceptación**:
  - _Dado_ que estoy viendo una imagen, _cuando_ ajusto el control de brillo, _entonces_ la imagen cambia de acuerdo con el valor ajustado.
  - _Dado_ que he realizado ajustes de brillo, _cuando_ reinicio la imagen, _entonces_ vuelve a los valores por defecto.

### 2. HU002 - Aplicación de filtro de bordes
- **Descripción**: _Como_ radiólogo, _quiero_ aplicar un filtro de bordes a la imagen médica _para_ identificar estructuras y contornos más claramente.
- **Criterios de aceptación**:
  - _Dado_ que estoy viendo una imagen, _cuando_ aplico el filtro de bordes, _entonces_ se resaltan los contornos principales.
  - _Dado_ que el filtro está activado, _cuando_ lo desactivo, _entonces_ la imagen vuelve a su estado original.

### 3. HU003 - Guardar configuraciones de visualización
- **Descripción**: _Como_ usuario, _quiero_ poder guardar mis configuraciones personalizadas de visualización _para_ poder reutilizarlas en futuras sesiones.
- **Criterios de aceptación**:
  - _Dado_ que he ajustado configuraciones, _cuando_ guardo las configuraciones, _entonces_ se almacenan para futuras sesiones.
  - _Dado_ que he guardado configuraciones, _cuando_ vuelvo a cargar la aplicación, _entonces_ puedo cargar mis configuraciones anteriores.

### 4. HU004 - Exportar imagen en varios formatos
- **Descripción**: _Como_ usuario, _quiero_ poder exportar la imagen con las modificaciones aplicadas _para_ guardarla en diferentes formatos (JPEG, PNG, TIFF).
- **Criterios de aceptación**:
  - _Dado_ que tengo una imagen modificada, _cuando_ selecciono exportar, _entonces_ puedo elegir entre diferentes formatos de imagen.
  - _Dado_ que he seleccionado un formato de exportación, _cuando_ confirmo, _entonces_ la imagen se guarda en el formato seleccionado.

### 5. HU005 - Zoom dinámico
- **Descripción**: _Como_ usuario, _quiero_ poder hacer zoom dinámico en áreas específicas de la imagen _para_ observar más detalles.
- **Criterios de aceptación**:
  - _Dado_ que estoy viendo una imagen, _cuando_ utilizo el control de zoom, _entonces_ puedo aumentar o disminuir el nivel de zoom en tiempo real.
  - _Dado_ que estoy utilizando zoom, _cuando_ hago doble clic en la imagen, _entonces_ el zoom se reinicia al nivel original.

---

## Historia de Usuario de Mayor Prioridad

### HU seleccionada: HU005 - Zoom dinámico

- **Justificación**: El zoom dinámico es una funcionalidad esencial en herramientas de visualización médica, ya que permite a los usuarios examinar áreas específicas con mayor detalle. Esto es crucial para la correcta interpretación de imágenes médicas, lo que tiene un impacto directo en la precisión diagnóstica.

---

## Descomposición de HU005 en Tareas

1. **Tarea 1**: Implementar controles de zoom dinámico en la interfaz.
   - _Descripción_: Crear los elementos de control en la interfaz para aumentar o disminuir el zoom.
   - _Tiempo estimado_: 4 horas.

2. **Tarea 2**: Conectar los controles de zoom con la visualización de imágenes.
   - _Descripción_: Integrar el zoom dinámico con la visualización de la imagen DICOM.
   - _Tiempo estimado_: 6 horas.

3. **Tarea 3**: Implementar el reinicio del zoom con doble clic.
   - _Descripción_: Añadir funcionalidad para restablecer el nivel de zoom a su valor original al hacer doble clic en la imagen.
   - _Tiempo estimado_: 2 horas.

4. **Tarea 4**: Pruebas y ajustes del zoom dinámico.
   - _Descripción_: Realizar pruebas en diferentes tipos de imágenes DICOM para asegurar la correcta funcionalidad del zoom.
   - _Tiempo estimado_: 3 horas.

---

## Registro del Trabajo

- **Issue 1**: [HU005-Tarea 1] Implementar controles de zoom dinámico en la interfaz.
  - _Comentario_: "Se implementaron los controles de zoom en la interfaz. Tiempo empleado: 4 horas."

- **Issue 2**: [HU005-Tarea 2] Conectar los controles de zoom con la visualización de imágenes.
  - _Comentario_: "Los controles de zoom están ahora conectados con la visualización de la imagen DICOM. Tiempo empleado: 6 horas."

- **Issue 3**: [HU005-Tarea 3] Implementar el reinicio del zoom con doble clic.
  - _Comentario_: "Añadida la funcionalidad de reinicio del zoom con doble clic. Tiempo empleado: 2 horas."

- **Issue 4**: [HU005-Tarea 4] Pruebas y ajustes del zoom dinámico.
  - _Comentario_: "Realizadas pruebas de funcionalidad en varias imágenes DICOM. Ajustes menores realizados. Tiempo empleado: 3 horas."
