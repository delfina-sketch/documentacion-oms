# Pantalla Locales

Esta pantalla centraliza la preparación de pedidos a nivel del local. A diferencia de la pantalla del depósito central, este panel incorpora de forma exclusiva el sub-módulo de Pickup, diseñado específicamente para administrar y controlar el ciclo completo de las órdenes destinadas a ser retiradas por el cliente final en el propio punto de venta.

<figure><img src="../../../../.gitbook/assets/Captura de pantalla 2026-05-20 a la(s) 09.44.46.png" alt=""><figcaption></figcaption></figure>

## Sección Pendientes de Armado

A diferencia del depósito central, las órdenes listadas en el panel general de un local físico pueden responder a tres naturalezas lógicas distintas según su destino(y si la marca tiene implementado omnicanalidad)

1. **Despacho Directo**: Pedidos asignados al local para ser preparados y entregados al operador logístico con destino final al domicilio del cliente.
2. **Transferencia Inter-Local:** Órdenes pendientes de armado cuyo propósito es abastecer o consolidar stock en otra sucursal de la marca.
3. **Retiro en Tienda Local**: Preparación preliminar de artículos que serán retirados físicamente por el cliente en ese mismo local.

## Sección "Pedidos de Pickup"

Concentra el ciclo de vida de las órdenes que interactúan con el cliente final en el punto de venta y se segmenta en tres instancias operativas:

### **Pendientes de Recepción (Configurable: ON/OFF)**

* **Condición de activación:** Esta pestaña se visualiza en el panel lateral únicamente si el local tiene encendida la variable de configuración `Pantalla de Recepción`.

{% hint style="info" %}
Si tenes dudas sobre esta configuración, podes consultar el apartado de [Locales](../../../locales/editar-local.md)
{% endhint %}

* **Comportamiento**: Muestra los pedidos en tránsito hacia el local cuyo origen es el Nodo Central u otra tienda.
* **Acciones**:
  * Botón \[Visualizar] (Ícono de ojo): Permite auditar el desglose de ítems antes de procesarlos.
  * Botón \[Recepcionar] (Color azul): Ejecuta el ingreso de la orden completa al inventario físico de la sucursal.

<figure><img src="../../../../.gitbook/assets/Captura de pantalla 2026-05-20 a la(s) 09.51.58.png" alt=""><figcaption></figcaption></figure>

### **Pedidos Pendientes de Confirmación**

Representa la instancia obligatoria donde el local debe validar y asegurar la posesión física de la mercadería antes de su retiro. La lógica interna muta según la configuración de la Pantalla de Pickeo:

#### **Con funcionalidad de "Pantalla de Pickeo"**&#x20;

* **Regla de Negocio - Stock Completo:** Si el pedido cuenta con todas sus unidades disponibles en la tienda, el botón \[Pickear] se presenta activo (color azul). Al presionarlo, el sistema inicia el flujo estándar de validación por código de barras descrito en módulos anteriores.

<figure><img src="../../../../.gitbook/assets/Captura de pantalla 2026-05-20 a la(s) 09.44.46 (1).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/Captura de pantalla 2026-05-20 a la(s) 10.32.20.png" alt=""><figcaption></figcaption></figure>



* **Regla de Negocio - Stock Incompleto** (Split / Omnicanal): Si la orden requiere de artículos adicionales en tránsito desde el Depósito Central u otra sucursal, el botón \[Pickear] permanece bloqueado / deshabilitado (color gris). El sistema restringe la acción para impedir picking parciales sin la consolidación bulto completa en la tienda. El operador puede pulsar el ícono de inspección visual (Ojo) para desplegar un modal informativo que detalla el `Estado de Despacho` de las partes faltantes e identifica explícitamente el origen de procedencia (ej. _Depósito Central_).&#x20;

<figure><img src="../../../../.gitbook/assets/Captura de pantalla 2026-05-20 a la(s) 09.44.58.png" alt=""><figcaption></figcaption></figure>

#### **Sin funcionalidad de "Pantalla de Pickeo"**&#x20;

* **Simplificación del Flujo:** Al prescindir de la verificación física por escáner manual, la tabla omite el control de picking.
* **Acciones**: Si el stock local es suficiente (`Stock local: Sí`), la interfaz expone directamente el botón \[Confirmar] (color verde) para autorizar la orden de manera expedita. El botón \[Rechazar] se expone en paralelo para gestionar excepciones o quiebres logísticos de stock.

<figure><img src="../../../../.gitbook/assets/Captura de pantalla 2026-05-20 a la(s) 09.51.00.png" alt=""><figcaption></figcaption></figure>

### **Pendientes de Entrega**

Pantalla que consolida las órdenes armadas que se encuentran físicamente resguardadas en la tienda esperando el retiro por parte del cliente.

<figure><img src="../../../../.gitbook/assets/Captura de pantalla 2026-05-20 a la(s) 10.45.35.png" alt=""><figcaption></figcaption></figure>



* **Regla de Control y Seguridad:** Para mitigar errores de entrega y resguardar la validez de la entrega legal, el sistema implementa un bloqueo de validación en dos pasos obligatorios:
  1. Botón \[Constancia]: Acción primaria obligatoria. Invoca e imprime el documento físico de conformidad que el cliente debe firmar al recibir sus productos.
  2. Botón \[Entregar]: Control final de cierre de orden. Este botón permanece deshabilitado por defecto. El sistema exige estrictamente que el operador haga clic primero en \[Constancia] para desbloquear la acción de \[Entregar]. Si este paso no se cumple, la interfaz no permitirá completar el despacho, garantizando la auditoría física del proceso.



## Sección "Historial de Pedidos"

Esta vista de consulta almacena el registro histórico de todas las órdenes que ya han completado con éxito su proceso de preparación física y han sido despachadas desde el depósito central los últimos 2 meses.&#x20;

Su propósito principal es permitir la trazabilidad de la operación y proveer herramientas rápidas de soporte post-despacho.

<figure><img src="../../../../.gitbook/assets/Captura de pantalla 2026-05-20 a la(s) 10.54.38.png" alt=""><figcaption></figcaption></figure>

