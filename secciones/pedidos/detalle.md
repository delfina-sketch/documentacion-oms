# Detalle de Pedido

## Descripción

Existen dos formas de acceder a una orden:

* **URL:** `/admin/orders/[id]` (ejemplo: `/admin/orders/233727`)
* Al seleccionar el icono del **ojo** en el listado de los pedidos.

Vista completa de un pedido individual con toda la información asociada: productos, cliente, pago, envio, facturación y comunicaciones.

<figure><img src="../../.gitbook/assets/Captura de pantalla 2026-05-18 a la(s) 11.32.01.png" alt=""><figcaption></figcaption></figure>

## Header

* **Breadcrumb:** Volver > Pedidos completos > Pedido #XXXXX
* **Numero de pedido** con badges de estado (ej: "Aprobado" verde, "Pendiente" amarillo)
* **Fecha y hora** de creación del pedido

## Detalle de la compra

Sección con la tabla de productos del pedido:

| Columna      | Descripcion                                          |
| ------------ | ---------------------------------------------------- |
| Producto     | Imagen thumbnail + nombre (link al producto)         |
| SKU          | Código SKU de la variante especifica                 |
| Deposito     | Depósito de donde sale el producto                   |
| Precio unit. | Precio unitario                                      |
| Cant.        | Cantidad comprada                                    |
| Descuento    | Porcentaje de descuento aplicado                     |
| Subtotal     | Subtotal de la linea (precio x cantidad - descuento) |

### <sub>Resumen de montos</sub>

* Subtotal productos
* Descuentos productos&#x20;
* Costo de envío
* Monto total

<figure><img src="../../.gitbook/assets/Captura de pantalla 2026-05-18 a la(s) 11.33.23.png" alt=""><figcaption></figcaption></figure>

## Panel lateral derecho

<figure><img src="../../.gitbook/assets/Captura de pantalla 2026-05-18 a la(s) 11.39.40.png" alt=""><figcaption></figcaption></figure>

### Cliente

* Nombre completo
* Email
* Telefono
* DNI/Documento

### Información de pago

* **Método de Pago:** Tipo general (ej: Transferencia)
* **Medio de Pago:** Gateway específico (ej: Mercado pago agregador)
* **Estado:** Badge con el estado del pago (Aprobado, Pendiente, Cancelado)
* **ID de pago:** Identificador de la transacción

### Etiquetas de retiro

Etiquetas de retiro en tienda generadas para este pedido(si aplica)

### Etiquetas de envío

Etiquetas de reenvio generadas (si aplica)

### Notas de credito

Notas de crédito emitidas para este pedido (si aplica)

### Descuentos extra

Si la orden tiene un descuento extra, por ejemplo: cupón de descuento por campaña de Marketing.

<figure><img src="../../.gitbook/assets/Captura de pantalla 2026-05-18 a la(s) 11.44.21.png" alt=""><figcaption></figcaption></figure>



## Información de envío

<figure><img src="../../.gitbook/assets/Captura de pantalla 2026-03-03 a la(s) 10.00.14 a. m..png" alt=""><figcaption></figcaption></figure>

Sección con los datos del envío:

* **Numero de envío:** Código único (ej: ENV-233727) con badge de estado
* **Método:** Tipo de envio (ej: Envio a domicilio)
* **Dirección:** Dirección completa de entrega
* **Operador logístico:** Empresa de transporte (ej: ANDREANI)
* **Costo total envío:** Monto del envío

### Paquetes

Lista de paquetes con:

* Numero de envio y estado
* Costo del paquete
* Productos incluidos (badges con nombre y cantidad)

## Información de facturación

Sección con los datos fiscales:

| Campo               | Descripcion                        |
| ------------------- | ---------------------------------- |
| Estado              | Badge: Pendiente, Facturado        |
| Nombre y apellido   | Datos del comprador                |
| Documento           | DNI/CUIT                           |
| Nro. de Comprobante | Numero de factura (si fue emitida) |
| Direccion           | Direccion fiscal                   |
| Localidad           | Ciudad                             |
| CP                  | Codigo postal                      |
| Telefono            | Telefono de contacto               |

## Mensajes al cliente

Tabla con el historial de comunicaciones enviadas al cliente:

| Columna         | Descripcion                                             |
| --------------- | ------------------------------------------------------- |
| Fecha de envio  | Fecha y hora del envio                                  |
| Nombre del mail | Tipo de email (ej: Pago Pendiente, Confirmacion compra) |
| Asunto          | Linea de asunto del email                               |
| Ver             | Icono de ojo para previsualizar el email enviado        |

## Comentarios

Seccion para notas internas del equipo:

* Lista de comentarios existentes
* Boton **+ Agregar comentario** para agregar una nota interna
