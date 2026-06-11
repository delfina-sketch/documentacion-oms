# Emails

#### Descripción <a href="#descripcion" id="descripcion"></a>

En los clientes del OMS, desde Notificaciones > Emails, se podrán editar vía HTML todos los emails transaccionales que se envían desde el OMS.

<figure><img src="../../.gitbook/assets/Captura de pantalla 2026-05-18 a la(s) 11.47.39.png" alt=""><figcaption></figcaption></figure>

Para editarlos, se deberán tener en cuenta variables (datos dinámicos) que no se podrán modificar ya que sino el mail se enviará de manera incorrecta o no se enviará. Las mismas se detallan más adelante.

#### Edición de emails <a href="#paso-a-paso-de-como-editar-los-mails" id="paso-a-paso-de-como-editar-los-mails"></a>

1\. Acceder a Notificaciones > Emails. Allí seleccionar el tipo de mail que se quiere editar:

<figure><img src="../../.gitbook/assets/Captura de pantalla 2026-05-18 a la(s) 11.47.39 (1).png" alt=""><figcaption></figcaption></figure>



2. En la pantalla de edición del email, se deberá editar el cuerpo del email en HTML.&#x20;
   1. Lateral izquierdo: Se mostrará el HTML editable
   2. Lateral derecho: Se muestra la preview del email. A medida que es editado en el HTML, los cambios se van viendo reflejados en esta sección.&#x20;

<figure><img src="../../.gitbook/assets/Captura de pantalla 2026-05-18 a la(s) 11.50.50.png" alt=""><figcaption></figcaption></figure>

También hay 3 botones accionables:

<figure><img src="../../.gitbook/assets/Captura de pantalla 2026-05-18 a la(s) 11.50.50 (1).png" alt=""><figcaption></figcaption></figure>

* Restaurar: si se editó el HTML y se necesita volver a la versión inicial, al clickear en este botón se restaurará con el HTML inicial.
* Variables: muestra las variables disponibles para su uso. Se trata de información dinámica que no debe ser editada.

<figure><img src="../../.gitbook/assets/Captura de pantalla 2026-05-18 a la(s) 11.52.22 (1).png" alt=""><figcaption></figcaption></figure>

* Enviar Test: mediante este botón se podrá enviar un email de prueba al correo colocado en el campo "Email" del modal. También se puede enviar un email de una orden específica.

<figure><img src="../../.gitbook/assets/Captura de pantalla 2026-05-18 a la(s) 11.52.29 (1).png" alt=""><figcaption></figcaption></figure>

### Variables <a href="#variables" id="variables"></a>

Son datos dinámicos que se muestran en los mails. Es muy importante que se incluyan estas variables en los mails para que el cliente pueda recibir la información correspondiente a su orden.

**Estas variables NO deben ser modificadas. Siempre se encuentran entre < >.**

* Mail de confirmación:
* ID de la orden: <%= decorated\_order.id %>
* Datos de envío:
  * Nombre: <%= decorated\_bill.full\_name %>
  * Dirección: <%= @order.choice.decorate.full\_address %
* Método de envío: <%= decorated\_order.shipping\_method %>
* Facturación:
  * Nombre: <%= decorated\_bill.full\_name %>
  * Dirección: <%= decorated\_bill.full\_address %>
  * Dirección: <%= decorated\_bill.location %>
  * País: <%= decorated\_bill.country\_name %>
* Método de pago: <%= decorated\_order.payment\_method %>
* Mail de Recupero:
  * Link recupero de carrito: <%= link\_to 'Recuperar carrito', order\_restore\_url(@order, utm\_source: 'newsletter', utm\_campaign: 'recupero\_de\_carritos', utm\_medium: 'email'), class:'common-btn' %>Asuntos de los emails (no editables)
