## Historias de Usuario Adicionales

### 1. HU001 - Cambio de brillo
- **Descripción**: _Como_ usuario, _quiero_ ajustar el brillo de la imagen médica _para_ mejorar la visibilidad de ciertos detalles.
- **Criterios de aceptación**:
  - _Dado_ un médico en iniciado en el programa, _cuando_ este tipo de usuario ajusta el control de brillo, _entonces_ la imagen solicitada y parametrizada cambia de acuerdo con el valor ajustado por el médico, adaptándose así a las necesidades de este.
  - _Dado_ un usuario que ya haya realizado ajustes de brillo, _cuando_ se quiera reiniciar la imagen, _entonces_ esta vuelve a los valores por defecto, aumentando la eficacia del requerimiento.

### 2. HU002 - Aplicación de filtro de bordes
- **Descripción**: _Como_ usuario, _quiero_ aplicar un filtro de bordes a la imagen médica _para_ identificar estructuras y contornos más claramente.
- **Criterios de aceptación**:
  - _Dado_ un médico en el programa con las imágenes a la vista, _cuando_ el filtro de bordes es activado, _entonces_ resaltan los contornos principales, ayudando al usuario a cumplir con lo requerido.
  - _Dado_ un usuario con el filtro de bordes activado, _cuando_ se desactiva, _entonces_ esta imagen debe volver a su estado original para asistir con mas rapidez.

### 3. HU003 - Guardar configuraciones de visualización
- **Descripción**: _Como_ usuario, _quiero_ poder guardar mis configuraciones personalizadas de visualización _para_ poder reutilizarlas en futuras sesiones.
- **Criterios de aceptación**:
  - _Dado_ un usuario inserto en el programa, _cuando_ modifique y guarde las configuraciones, _entonces_ se genera un guardado en el software para así el médico pueda retomar la sesión y no olvidar ni perder su avance.
  - _Dado_ un usuario que haya guardado sus configuraciones, _cuando_ se requiera cargar la aplicación, _entonces_ sus configuraciones anteriores se reestablecerán al punto en el que las dejó guardadas, siendo así una ayuda mas eficaz a la hora de retomar un trabajo.

### 4. HU004 - Exportar imagen en varios formatos
- **Descripción**: _Como_ usuario, _quiero_ poder exportar la imagen con las modificaciones aplicadas _para_ guardarla en diferentes formatos (JPEG, PNG, TIFF).
- **Criterios de aceptación**:
  - _Dado_ un usuario inserto en el programa, _cuando_ este tenga una imagen preparada para exportar, _entonces_ se pueda elegir entre diferentes formatos de imagen con el fin de ofrecerle comodidad al usuario.
  - _Dado_ un usuario inserto en el programa, _cuando_ haya seleccionado el formato, _entonces_ el tipo de imagen se almacena correctamente dentro del sistema.

### 5. HU005 - Sistema de login
- **Descripción**: _Como_ Médico (usuario), _quiero_ tener un sistema de login y tener una cuenta propia, _para_ tener mis estadísticas y privacidad a la hora de realizar las consultas.
- **Criterios de aceptación**:
  - _Dado_ un usuario inserto en el programa, _cuando_ este haya ingresado al software, _entonces_ exista la posibilidad de iniciar sesión para así tener un porcentaje mayor de privacidad y protección de datos a la hora de consultas.
  - _Dado_ un usuario logeado en el sistema, _cuando_ se requiera desconectar, _entonces_ exista la chance de cerrar la sesión directamente, y así tener ese proceso cíclico de inicio-cierre de la cuenta.

### 6. HU006 - Zoom dinámico
- **Descripción**: _Como_ usuario, _quiero_ poder hacer zoom dinámico en áreas específicas de la imagen _para_ observar más detalles.
- **Criterios de aceptación**:
  - _Dado_ un médico inserto en el programa con sus imágenes respectivas, _cuando_ está viendo una y utiliza el control de zoom, _entonces_ puede aumentar o disminuir el nivel de zoom en tiempo real, ayudando sustancialmente a ofrecer una vista dinámica de la imagen
  - _Dado_ un médico inserto en el programa, _cuando_ en pleno zoom haga doble clic en la imagen, _entonces_ el zoom se reinicia al nivel original y se puede realizar otro enfoque a la acción.

---

## Historia de Usuario de Mayor Prioridad

### HU seleccionada: HU006 - Zoom dinámico

- **Justificación**: El zoom dinámico es una funcionalidad esencial en herramientas de visualización médica, ya que permite a los usuarios examinar áreas específicas con mayor detalle. Esto es crucial para la correcta interpretación de imágenes médicas, lo que tiene un impacto directo en la precisión diagnóstica.

---

## Descomposición de HU005 en Tareas

1. **Tarea 1**: Implementar el sistema de registro de usuarios.
   - _Descripción_: Crear la funcionalidad a nivel de backend que permita a los usuarios crear una cuenta con credenciales seguras (nombre de usuario y contraseña).
   - _Tiempo estimado_: 3 horas.

2. **Tarea 2**: Implementar el sistema de inicio/creación de sesión.
   - _Descripción_: Desarrollar la funcionalidad, a nivel de frontend, que permita a los usuarios iniciar sesión en el sistema utilizando sus credenciales, o por el otro lado crear una cuenta con credenciales impartidas por el usuario mismo.
   - _Tiempo estimado_: 2 horas.

3. **Tarea 3**: Conectar el sistema de login con el frontend.
   - _Descripción_: Ligar y relacionar lo realizado a nivel de backend y frontend para levantar elementos de la interfaz de usuario para el login (formularios de usuario/contraseña) y la creación de cuentas.
   - _Tiempo estimado_: 3 horas.

4. **Tarea 4**: Implementar la funcionalidad de cierre de sesión.
   - _Descripción_: Desarrollar la funcionalidad que permita a los usuarios cerrar sesión, eliminando cualquier token o sesión activa.
   - _Tiempo estimado_: 1 horas.

---

## Descomposición de HU006 en Tareas

1. **Tarea 1**: Implementar controles de zoom dinámico en la interfaz.
   - _Descripción_: Crear los elementos de control en la interfaz para aumentar o disminuir el zoom.
   - _Tiempo estimado_: 3 horas.

2. **Tarea 2**: Conectar los controles de zoom con la visualización de imágenes.
   - _Descripción_: Integrar el zoom dinámico con la visualización de la imagen DICOM.
   - _Tiempo estimado_: 1 horas.

3. **Tarea 3**: Implementar el reinicio del zoom con doble clic.
   - _Descripción_: Añadir funcionalidad para restablecer el nivel de zoom a su valor original al hacer doble clic en la imagen.
   - _Tiempo estimado_: 2 horas.

4. **Tarea 4**: Pruebas y ajustes del zoom dinámico.
   - _Descripción_: Realizar pruebas en diferentes tipos de imágenes DICOM para asegurar la correcta funcionalidad del zoom.
   - _Tiempo estimado_: 2 horas.

---

## Registro del Trabajo

- **Issue 1**: [HU006-Tarea 1] Implementar controles de zoom dinámico en la interfaz.
  - _Comentario_: "Se implementaron los controles de zoom en la interfaz. Tiempo empleado: 1 horas."

- **Issue 2**: [HU006-Tarea 2] Conectar los controles de zoom con la visualización de imágenes.
  - _Comentario_: "Los controles de zoom están ahora conectados con la visualización de la imagen DICOM. Tiempo empleado: 0,5 horas."

- **Issue 3**: [HU006-Tarea 3] Implementar el reinicio del zoom con doble clic.
  - _Comentario_: "Añadida la funcionalidad de reinicio del zoom con doble clic. Tiempo empleado: 0,5 horas."

- **Issue 4**: [HU006-Tarea 4] Pruebas y ajustes del zoom dinámico.
  - _Comentario_: "Realizadas pruebas de funcionalidad en varias imágenes DICOM. Ajustes menores realizados. Tiempo empleado: 2 horas."
