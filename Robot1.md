# Robot — Paso 1

## Descripción

Aqui como tal se modela un robot básico. El robot puede estar encendido o apagado, conoce su posición actual mediante coordenadas cartesianas bidimensionales y tiene una orientación.
Y solo puede orientarse hacia cuatro direcciones: Norte, Sur, Este u Oeste.
También puede girar 90° en sentido horario o antihorario y avanzar una distancia determinada en la dirección hacia la cual está orientado.

## Clases

### Robot

Representa al robot y contiene su estado, posición y orientación.

**Atributos:**

* `encendido`: indica si el robot está encendido o apagado.
* `x`: coordenada horizontal.
* `y`: coordenada vertical.
* `orientacion`: dirección actual del robot.

**Métodos:**

* `estaEncendido()`
* `encender()`
* `apagar()`
* `getX()`
* `getY()`
* `getOrientacion()`
* `girarHorario()`
* `girarAntihorario()`
* `avanzar(distancia)`

### Orientacion

Es una enumeración que representa las cuatro posibles orientaciones del robot:

* Norte
* Sur
* Este
* Oeste




<img width="424" height="701" alt="Captura1" src="https://github.com/user-attachments/assets/3d237419-0f4d-443c-94e1-76c3d9194679" />

