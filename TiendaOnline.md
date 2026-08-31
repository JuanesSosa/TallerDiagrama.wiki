# Tienda Online

## Descripción

El modelo representa una tienda online en la que los clientes pueden realizar pedidos de productos y efectuar pagos mediante diferentes métodos.

También se modelan los diferentes tipos de usuarios del sistema: clientes y administradores.

## Relaciones principales

* Un cliente puede realizar varios pedidos.
* Cada pedido pertenece a un único cliente.
* Un pedido está compuesto por uno o más detalles de pedido.
* Cada detalle corresponde a un producto y registra la cantidad comprada.
* Los productos pertenecen al catálogo y pueden aparecer en diferentes pedidos.
* Los detalles dependen del pedido mediante una relación de composición.
* El producto no depende del pedido y continúa existiendo aunque este sea eliminado.
* Los pagos se especializan en tarjeta de crédito, transferencia bancaria y PayPal.
* Cliente y Administrador heredan de Usuario.

<img width="777" height="735" alt="Captura" src="https://github.com/user-attachments/assets/f69dde0a-e620-435c-a3cc-e9d3d66847d3" />
