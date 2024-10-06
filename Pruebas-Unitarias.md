### Casos de prueba

En base a la historia de usuario [HU005: Sistema de login](https://github.com/R1cky09/GRP-6-2024-PROYINF/issues/15) se realizan casos de prueba en base a esta misma, con el fin de demostrar y descubrir falencias o un efectivo funcionamiento del programa. Para estos casos de prueba es importante considerar que todos deben estar ligados a un **endpoint** en su funcionamiento, con el fin de mostrar la conexión y que la finalidad sea realizada de buena manera.

Previo a señalar los casos de uso, se mostrarán los **endpoints** en los que se basarán estas pruebas y cuales de estas mismas serán tomadas en cuenta para el contexto:

- Registro
  - Incorrecto
  - Correcto
- Ingreso
  - Incorrecto
  - Correcto

Como se aprecia en la lista, los **endpoints** son tanto el registro de usuario como el ingreso del mismo, donde los casos de prueba para cada uno corresponden tanto a uno exitoso como a uno erróneo, indagando por el código y las respuestas que las pruebas entregan:

Es importante señalar que para estos casos de prueba se utiliza **unittest* como framework principal para realizar el procedimiento que requieren estos casos para ser levantados, siendo este framework un enfoque principal en automatizar este tipo de ejecuciones, organizando las instrucciones en métodos automatizados y mensajes de salida. Lo importante que es utilizar unittest para estos contextos, son la habilidad de tener pruebas consistentes que se ejecuten todos de manera correcta e igual (siempre y cuando basándose en lo que necesite el usuario) y que cada una realice de forma independiente su ejecución, ahondando credenciales incorrectas como usos repetitivos, como los que se verán a continuación:

## Caso [Registro](https://github.com/R1cky09/GRP-6-2024-PROYINF/blob/main/tests/test_register.py) Correcto

Con una base de datos (MongoDB) previamente creada e insertada en el sistema, se da paso al registro de usuario con el método *test_registro_correcto()*, proceso donde, al ya estar conectado el código a la base de datos, se envían credenciales para crear un usuario nuevo y que este se almacene dentro de la DB, utilizando las siguientes credenciales:
```python
user_data = {"username": "new_user", "email": "new_user@example.com", "password": "new_password"}
```

Con esto el código espera que se entregue un código de validación correcto y acorde a lo que se busca con los valores esperados y entregados. Frente a esto, se realiza la siguiente tabla para mostrar *inputs*, *salidas esperadas* y *contexto de ejecución*:

| Inputs                              | Salida Esperada                 | Contexto de Ejecución            |
|-------------------------------------|---------------------------------|----------------------------------|
| Usuario: `new_user`, Email: `new_user@example.com`, Contraseña: `new_password` | Usuario registrado con éxito (Código 201) | Usuario no registrado y formulario exitoso |

Tal como señala el [screenshot](https://github.com/R1cky09/GRP-6-2024-PROYINF/blob/main/tests/screenshots/test_registro_correcto_e_incorrecto.jpg) la salida se vería de la siguiente manera:

```bash
C:\Users\reyes\Documents\proyectaanalisis\taller\tests> python .\test_register.py
{'message': 'Usuario registrado con éxito'}
Código de estado esperado: 201, Código de estado obtenido: 201
----------------------------------------------------------------------
```

## Caso [Registro](https://github.com/R1cky09/GRP-6-2024-PROYINF/blob/main/tests/test_register.py) Incorrecto

Con una base de datos ya creada y con usuarios previamente registrados, se levanta la situación de registrarse nuevamente utilizando parámetros ya existentes utilizando la función *test_registro_email_existente()*, es decir, que un usuario vuelva a registrarse con sus mismas credenciales ya creadas, utilizando los siguientes datos:
```python
user_data = {"username": "existente", "email": "existente@example.com", "password": "existente"}
```
Al realizar la prueba, se espera que exista un error al haber utilizado valores ya utilizados en un registro anterior. Con esto, se realiza la siguiente tabla:

| Inputs                              | Salida Esperada                 | Contexto de Ejecución            |
|-------------------------------------|---------------------------------|----------------------------------|
| Usuario: `existente`, Email: `existente@example.com`, Contraseña: `existente` | Error de registro | Usuario ya registrado |

Tal como señala el [screenshot](https://github.com/R1cky09/GRP-6-2024-PROYINF/blob/main/tests/screenshots/test_registro_correcto_e_incorrecto.jpg) la salida se vería de la siguiente manera:

```bash
C:\Users\reyes\Documents\proyectaanalisis\taller\tests> python .\test_register.py
Error registrando al usuario: E11000 duplicate key error collection: DICOM.users index: username_1 dup key: { username: "existente" }
Código de estado esperado: 400, Código de estado obtenido: 400
----------------------------------------------------------------------
```

## Caso [Inicio de sesión](https://github.com/R1cky09/GRP-6-2024-PROYINF/blob/main/tests/test_login.py) Correcto

Con la base de datos ya constituida y con usuarios ya creados, con el método *test_login_correcto* se levanta una situación donde se hace un inicio de sesión sobre un usuario ya registrado, utilizando los siguientes parámetros:
```python
user_data = {"username": "test", "password": "test"}
```
Cabe destacar que no es necesario utilizar email ya que no corresponde a un registro. Frente a esto, se ejecuta la prueba esperando un ingreso exitoso a la plataforma. Con esto, se realiza la tabla para ahondar mas en detalle lo que se busca y se hace con la prueba:

| Inputs                              | Salida Esperada                 | Contexto de Ejecución            |
|-------------------------------------|---------------------------------|----------------------------------|
| Usuario: `test`, Contraseña: `test` | Inicio de sesión exitoso | Email registrado, inicio activo |

Tal como señala el [screenshot](https://github.com/R1cky09/GRP-6-2024-PROYINF/blob/main/tests/screenshots/test_login_correcto_e_incorrecto.jpg) la salida se vería de la siguiente manera:
```bash
PS C:\Users\reyes\Documents\proyectanalisis\taller\tests> python .\test_login.py
{'message': 'Inicio de sesión exitoso'}
Código de estado esperado: 200, Código de estado obtenido: 200
----------------------------------------------------------------------
```

## Caso [Inicio de sesión](https://github.com/R1cky09/GRP-6-2024-PROYINF/blob/main/tests/test_login.py) Incorrecto

Frente a una base de datos ya compuesta y un usuario ya registrado, se procede a realizar una prueba con el método *test_login_incorrecto()* con el fin de ingresar de una manera incorrecta a la plataforma, logrando así no poder entrar a esta debido a credenciales erróneas sobre un usuario ya inserto en la base de datos. Los datos a utilizar serán los siguientes, donde se modificaría expresamente la contraseña:

```python
user_data = {"username": "user", "password": "noeslacontraseña"}
```

Con esto se intenta iniciar sesión en la plataforma, aunque se busca, como prueba, que el ingreso sea erróneo y no se pueda entrar. Con esto, se realiza la tabla de bloques:

| Inputs                              | Salida Esperada                 | Contexto de Ejecución            |
|-------------------------------------|---------------------------------|----------------------------------|
| Usuario: `user`, Contraseña: `noeslacontraseña` | Inicio de sesión incorrecto| Email registrado, inicio activo |

Tal como señala el [screenshot](https://github.com/R1cky09/GRP-6-2024-PROYINF/blob/main/tests/screenshots/test_login_correcto_e_incorrecto.jpg) la salida se vería de la siguiente manera:
```bash
PS C:\Users\reyes\Documents\proyectanalisis\taller\tests> python .\test_login.py
{'message': 'Usuario o contraseña incorrectos'}
Código de estado esperado: 401, Código de estado obtenido: 401
----------------------------------------------------------------------
```