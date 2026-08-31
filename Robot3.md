# Robot — Paso 3

## Descripción
En este tercer paso se incorporan los sensores que forman parte de los robots.
Todos los sensores tienen un identificador único y pueden transmitir un flujo de información.
Sabiendo que hay dos tipos de sensores que son:

Sensor visual o cámara.

Sensor de proximidad.

El sensor visual tiene una resolución en megapíxeles y transmite una imagen representada mediante valores de píxeles en blanco y negro.
El sensor de proximidad tiene una distancia mínima configurable. Al transmitir información, proporciona la distancia hacia el obstáculo más cercano en cada orientación y puede generar una alarma cuando detecta un obstáculo a una distancia menor que la configurada.


## Clases principales

### Sensor

Es la clase abstracta que representa cualquier sensor del robot.

**Atributo:**

* `identificador`: identificador único del sensor.

**Métodos:**

* `getIdentificador()`
* `transmitir()`
* `getRobot()`

### SensorVisual

Representa una cámara.

**Atributo:**

* `resolucionMegapixeles`

**Métodos:**

* `getResolucion()`
* `transmitir()`

### SensorProximidad

Representa un sensor que detecta obstáculos.

**Atributo:**

* `distanciaMinima`

**Métodos:**

* `getDistanciaMinima()`
* `setDistanciaMinima()`
* `transmitir()`
* `generarAlarma()`

### Robot

El robot puede:

* Consultar sus sensores.
* Agregar sensores.
* Eliminar sensores.

<img width="485" height="715" alt="Captura3" src="https://github.com/user-attachments/assets/b0dc6600-45a1-4710-957b-6c34cdbf287e" />

