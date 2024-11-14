En el presente se solicitan pruebas de carga utilizando un número alto de usuarios para este tipo de contextos, con el fin de abarcar carga total y cuánto puede abarcar el sistema y el proyecto sin que se caiga. Para definir y tener algo tangible con respecto a esto, se utiliza Apache JMeter para levantar pruebas utilizando 50, 100, 150 y 200 usuarios en un periodo similar.

Frente a esto, las observaciones son las siguientes:

# Prueba con 50 usuarios

### Observaciones
El gráfico muestra un tiempo de respuesta estable, comenzando alrededor de 4 ms y luego estabilizándose en este rango.
No se observan picos significativos ni un aumento del tiempo de respuesta durante la prueba.

### Conclusión
La aplicación maneja bien la carga de 50 usuarios concurrentes. El tiempo de respuesta es consistente y bajo, lo que indica que el backend puede manejar esta cantidad de solicitudes simultáneas sin problemas.

Con esto, se muestra un gráfico que muestra la demora de las __requests__, la cual se observa en la siguiente imagen:

![50](https://raw.githubusercontent.com/R1cky09/GRP-6-2024-PROYINF/refs/heads/main/loadtests/50_usuariosPOST_Search.png)

Estado de la API: Estable y sin errores.

# Prueba con 100 usuarios

### Observaciones
El tiempo de respuesta promedio aumenta ligeramente, con picos que llegan a 7-8 ms al inicio.
Después de estos picos iniciales, el tiempo de respuesta se estabiliza alrededor de 5-6 ms.
El comportamiento es relativamente estable, pero hay un pequeño aumento en el tiempo de respuesta en comparación con la prueba de 50 usuarios.

### Conclusión
La API sigue manejando la carga de manera aceptable, aunque se nota un pequeño incremento en el tiempo de respuesta.
Es probable que el backend esté empezando a alcanzar su capacidad límite, pero aún no se observan errores o tiempos de respuesta críticos.

Con esto, se muestra un gráfico que muestra la demora de las __requests__, la cual se observa en la siguiente imagen:

![100](https://raw.githubusercontent.com/R1cky09/GRP-6-2024-PROYINF/refs/heads/main/loadtests/100_usuariosPOST_Search.png)

Estado de la API: Estable con una ligera degradación en el rendimiento.

# Prueba con 150 usuarios

### Observaciones

El gráfico muestra un aumento notable en el tiempo de respuesta al principio, alcanzando alrededor de 8 ms.
Después de los picos iniciales, el tiempo de respuesta se mantiene en un rango más alto, entre 6-8 ms.
Se observan fluctuaciones en el tiempo de respuesta, lo que indica que el servidor está bajo una carga significativa.

### Conclusión

La API comienza a mostrar signos de sobrecarga. Aunque el tiempo de respuesta es aceptable para cargas moderadas, la variabilidad y los picos indican que el servidor está llegando a su límite.
Posible Causa: Limitaciones en la capacidad del servidor para manejar múltiples conexiones simultáneas, o cuellos de botella en la base de datos.

Estado de la API: Degradada, pero aún operativa.

Sorprendentemente, la API maneja bien esta carga, mostrando tiempos de respuesta similares a los de la prueba de 50 usuarios.
Esto puede indicar que el backend tiene un comportamiento adaptativo o que la prueba de 150 usuarios creó una carga inicial que estabilizó el servidor para la prueba siguiente.
Posible Causa: Optimización del manejo de conexiones en el backend o ajustes en la caché del servidor después de la prueba de 150 usuarios.

![150](https://raw.githubusercontent.com/R1cky09/GRP-6-2024-PROYINF/refs/heads/main/loadtests/150_usuariosPOST_Search.pmg.png)

Estado de la API: Estable, sin sobrecarga aparente.

# Prueba con 200 usuarios

En la prueba de 200 usuarios concurrentes, el tiempo de respuesta fue relativamente estable, con un promedio alrededor de 4-5 ms, similar a la prueba de 50 usuarios. Sin embargo, se observó una cantidad menor de puntos en el gráfico de tiempo de respuesta, lo que indica que no todas las solicitudes fueron procesadas correctamente.

Posible Explicación:
Si el servidor no pudo manejar la carga de 200 usuarios concurrentes, algunas solicitudes podrían haber fallado. En JMeter, las solicitudes fallidas no se muestran en el gráfico de tiempo de respuesta, lo que resulta en menos puntos. Esto puede deberse a errores HTTP (como 500, 502) o a solicitudes que excedieron el tiempo de espera (timeout), siendo rechazadas por el servidor.

![200](https://raw.githubusercontent.com/R1cky09/GRP-6-2024-PROYINF/refs/heads/main/loadtests/200_usuariosPOST_Search.png)

Estado de la API:
La API parece ser capaz de manejar hasta 200 usuarios concurrentes bajo ciertas condiciones, pero la menor cantidad de puntos en el gráfico sugiere problemas de rendimiento bajo cargas muy altas.