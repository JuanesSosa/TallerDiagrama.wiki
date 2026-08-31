# Robot — Paso 2

## Descripción

Para el segundo paso pues como tal se amplía el modelo del robot para permitir su utilización en diferentes escenarios de exploración.
Cada escenario tiene un nombre y está definido por una esquina superior y una esquina inferior mediante coordenadas X y Y.
Un escenario puede tener varios robots, pero cada robot solamente puede recorrer un escenario a la vez.
También se incorporan las tareas globales. Una tarea tiene una descripción y una prioridad entre 1 y 10. Un robot debe tener al menos una tarea y puede tener varias tareas al mismo tiempo.
Una misma tarea puede ser asignada a diferentes robots.


## Clases principales

### Robot

Además de las funciones del paso anterior, ahora permite:

* Asignar tareas.
* Eliminar tareas.
* Consultar sus tareas.
* Conocer el escenario que está recorriendo.

### Escenario

Representa el área rectangular donde se realiza la exploración.

**Atributos:**

* `nombre`
* `esquinaSuperiorX`
* `esquinaSuperiorY`
* `esquinaInferiorX`
* `esquinaInferiorY`

**Métodos:**

* `getNombre()`
* `getEsquinaSuperior()`
* `getEsquinaInferior()`
* `asignarRobot()`
* `eliminarRobot()`
* `getRobots()`

### Tarea

Representa una tarea que puede ser realizada por uno o varios robots.

**Atributos:**

* `descripcion`
* `prioridad`

**Métodos:**

* `getDescripcion()`
* `setDescripcion()`
* `getPrioridad()`
* `setPrioridad()`

### Coordenada

Representa una posición mediante:

* `x`
* `y`

<img width="588" height="688" alt="Captura2" src="https://github.com/user-attachments/assets/e7a0b1aa-f1fa-4f95-b2d3-8f480be76888" />

