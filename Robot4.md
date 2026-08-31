# Robot — Paso 4

## Descripción

Para este cuarto y ultimo paso completamos el modelo incorporando obstáculos y equipos.
Los escenarios ahora pueden contener obstáculos. Cada obstáculo pertenece exclusivamente a un escenario y está definido por una lista de coordenadas que forman un polígono.
También se incorporan los equipos. Un equipo está formado por robots y tiene un nombre.
Un robot puede pertenecer como máximo a un equipo, aunque también puede no pertenecer a ninguno.
Finalmente, un escenario puede informar qué equipos están presentes en él.

## Clases nuevas

### Obstaculo

Representa un obstáculo ubicado dentro de un escenario.

**Atributo:**

* `coordenadas`: lista de coordenadas que forman el polígono.

**Método:**

* `getCoordenadas()`

Los obstáculos solamente pueden ser creados, eliminados y consultados desde el escenario.

### Equipo

Representa un grupo de robots.

**Atributo:**

* `nombre`

**Métodos:**

* `getNombre()`
* `setNombre()`
* `agregarRobot()`
* `eliminarRobot()`
* `getRobots()`

## Relaciones importantes

### Escenario — Obstáculo

La relación es de **composición**:

`Escenario *-- Obstaculo`

Los obstáculos son propios del escenario y sólo pueden ser accedidos desde él.

### Obstáculo — Coordenada

Un obstáculo está formado por varias coordenadas que representan su polígono.

### Equipo — Robot

Un equipo puede contener varios robots.

Un robot puede pertenecer a:

* un equipo; o
* ningún equipo.

Por eso, desde `Robot` hacia `Equipo` la multiplicidad es `0..1`.

### Escenario — Equipo

El escenario puede informar los equipos que están con el o presentes en el por así decirlo.

<img width="690" height="755" alt="Captura4" src="https://github.com/user-attachments/assets/35f49617-5540-45f5-89c2-f23e88e4a7e2" />

