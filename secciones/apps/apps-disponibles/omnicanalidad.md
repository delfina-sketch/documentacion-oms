# Omnicanalidad

Esta sección permite administrar y parametrizar de forma centralizada los depósitos, establecer buffers de seguridad y definir las reglas lógicas de priorización para el despacho inteligente de pedidos.

## **Reglas de Priorización**

Permite configurar el orden de prioridad y las lógicas automáticas mediante las cuales el sistema asignará un artículo de un pedido a un depósito determinado.

* Orden de Prioridad (Drag & Drop): Permite ordenar jerárquicamente las reglas activas. El sistema procesará las reglas en orden numérico correlativo (1 = Mayor prioridad).
* Reglas Configurables (switches de activación):
  * Priorizar un depósito específico: Dirige el pedido a un depósito predeterminado (ej. _Depósito Central_) siempre y cuando este cuente con al menos un SKU disponible en stock. Cuenta con un botón de \[Configurar] para parametrizar el nodo principal.
  * Minimizar la cantidad de envíos (splits): Busca consolidar la mayor parte de los artículos del pedido en un único depósito, evitando dividir la orden en múltiples entregas.
  * Priorizar por Código Postal: Asocia rangos de códigos postales a depósitos o locales específicos para automatizar la asignación por cercanía geográfica.
  * Priorizar por profundidad de stock: El sistema prioriza y asigna el pedido de forma automática al depósito que posea la mayor cantidad de unidades disponibles del producto.

## **Buffer de Locales**

Permite automatizar el encendido o apagado de un local en el flujo omnicanal (disponibilidad para recibir pedidos) según variables de control de inventario y capacidad operativa.

* Buffer de pedidos pendientes: Campo numérico para definir la cantidad máxima de pedidos en cola permitidos. Al alcanzar este límite, el local se apaga automáticamente del flujo.
* Buffer de stock disponible: Campo numérico para establecer el inventario mínimo requerido. Si las existencias caen por debajo de este número, el local deja de mostrarse como opción de despacho/retiro.

## **API de Actualización de Locales**

Sección dedicada a la integración técnica con sistemas externos para la gestión de locales.

* Activar API externa: Switch que permite habilitar o deshabilitar la comunicación.
* Generación de Tokens: Genera un _Bearer token_ de seguridad para que herramientas de terceros (como ERPs o WMS) interactúen mediante API.
* Visualización: Muestra el estado del token (`API activa`) y proporciona un acceso directo mediante el botón.

## **Depósitos Disponibles**

Matriz de control individual para habilitar o deshabilitar la participación de los locales en la estrategia omnicanal.

* Filtros y Búsqueda: Incluye una barra de búsqueda por nombre y selectores de estado rápido (`Todos`, `Habilitados`, `No habilitados`).
* Estructura de la Tabla de Locales:
  * Local: Muestra el nombre comercial y la dirección física del establecimiento.
  * Provincia: Identifica la jurisdicción geográfica (ej. Capital Federal, Buenos Aires).
  * Prioridad: Muestra la etiqueta de prioridad específica asignada individualmente a un local (ej. `#1`).
  * Omni (Switch de Estado): Control individual en línea para activar o desactivar el local del circuito omnicanal de forma inmediata.
