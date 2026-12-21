# 01 - Relevamiento

**Proyecto:** Sistema de gestión para la tienda de maquillaje "Makeup Cherry"
**Autora:** Kelly Magali Bogado
**Versión:** 1.3

> Caso de estudio ficticio, creado con fines de práctica y portafolio. La tienda, los usuarios y las entrevistas son simulados.

---

## 1. Contexto

Makeup Cherry es una tienda de maquillaje que opera exclusivamente de forma online. No cuenta con local físico: las entregas se realizan en puntos de encuentro acordados con cada clienta (zona céntrica o paradas de transporte). Los pedidos se reciben principalmente por WhatsApp e Instagram, y en menor medida por Facebook.

El negocio está a cargo de dos personas: la dueña, responsable de la publicación de productos y del control de vencimientos, y una encargada, responsable de la atención a clientas, la gestión de pedidos y el control de stock.

Las ventas tienen un volumen estable, pero toda la información se gestiona en una planilla de Excel actualizada manualmente, lo que genera pérdida de información y falta de visibilidad sobre el estado del negocio.

## 2. Técnica de relevamiento

Se realizó una entrevista (simulada) con la dueña y la encargada, complementada con la observación del proceso de venta durante una jornada.

| Pregunta | Respuesta |
|---|---|
| ¿Cómo registran el stock actualmente? | En una planilla de Excel, que la encargada actualiza manualmente al final del día. |
| ¿Por qué canales reciben los pedidos? | Por WhatsApp e Instagram. También publicamos productos en canales de Facebook, donde llegan consultas. |
| ¿Qué problemas les preocupan actualmente? | Vender productos con precios desactualizados, ofrecer productos sin stock y perder pedidos por no haberlos registrado antes. |
| ¿Cómo controlan las fechas de vencimiento? | Algunos productos tienen vencimiento por lote y se consulta a través de los códigos de fabricación según la marca. Lo realiza la dueña, pero no de forma constante. |
| ¿Qué información les gustaría tener? | Los productos en stock, los productos con precios o vencimientos pendientes de actualizar y el estado de pago de cada pedido, con la posibilidad de emitir un comprobante si la clienta lo solicita. |

## 3. Situación actual (proceso AS-IS)

1. La clienta realiza el pedido por WhatsApp, Instagram o Facebook.
2. La encargada verifica la disponibilidad de los productos en la planilla de Excel.
3. Si hay stock, confirma el pedido y verifica manualmente si la clienta realizó la transferencia. No se emiten comprobantes de compra.
4. Se coordina la entrega en un punto de encuentro.
5. Al final del día, la encargada actualiza la planilla con las ventas realizadas.
6. La dueña publica los productos nuevos en redes sociales y revisa ocasionalmente los vencimientos.

## 4. Problemas detectados

- **P1.** Se ofrecen productos sin stock porque la planilla no se actualiza en tiempo real.
- **P2.** Los precios publicados no siempre están actualizados.
- **P3.** Se pierden pedidos porque se reciben por tres canales distintos y no se registran en un único lugar.
- **P4.** No existe un control sistemático de vencimientos, con riesgo de vender productos vencidos.
- **P5.** No se registra de forma ordenada el estado de pago de cada pedido ni se emiten comprobantes.
- **P6.** No existen reportes de ventas que permitan tomar decisiones de compra.
- **P7.** Las clientas no encuentran fácilmente productos adecuados (tono, tipo de piel), lo que genera muchas consultas por mensaje.

## 5. Objetivo del sistema

Desarrollar un sistema web que centralice las ventas online, mantenga el stock y los precios actualizados en tiempo real, organice los pedidos y sus pagos, alerte sobre stock bajo y productos próximos a vencer, y brinde reportes de ventas para la toma de decisiones.

## 6. Actores

| Actor | Descripción |
|---|---|
| Clienta | Navega el catálogo, filtra productos, realiza pedidos y descarga el comprobante de compra. |
| Encargada | Gestiona los pedidos y su estado de pago, coordina las entregas y actualiza el stock. |
| Administradora (dueña) | Carga y actualiza productos, precios y vencimientos, consulta los reportes de ventas y gestiona las cuentas y roles de las usuarias. |

## 7. Alcance

**Incluye:**
- Catálogo online con filtros por marca, categoría, tono y tipo de piel.
- Carrito y registro de pedidos con estados (pendiente, pagado, entregado, cancelado).
- Registro del estado de pago y generación de comprobantes.
- Gestión de productos, precios, stock y vencimientos.
- Alertas de stock bajo y de productos próximos a vencer.
- Reportes de ventas (productos más vendidos, ventas por período).

**No incluye:**
- Procesamiento de pagos reales (se simulan).
- Envíos y logística.
- Aplicación móvil nativa (el sistema será web y accesible desde el navegador del celular).
- Integración automática con WhatsApp, Instagram o Facebook.
- Almacenamiento de datos de tarjetas de crédito o débito (los pagos se simulan).

## 8. Supuestos y restricciones

- El sistema será web y adaptable a dispositivos móviles.
- La carga inicial de productos se realizará a partir de la planilla de Excel actual.
- Ambas usuarias internas cuentan con un celular con acceso a internet.
- El sistema se accederá exclusivamente mediante HTTPS.

## 9. Beneficios esperados

- Eliminar la venta de productos sin stock.
- Mantener los precios siempre actualizados.
- Evitar la pérdida de pedidos.
- Reducir las pérdidas por productos vencidos.
- Contar con comprobantes para cada pedido.
- Tomar decisiones de compra basadas en datos.

## 10. Datos sensibles

- **Mail y contraseña** (nivel alto): se usan en el registro y el inicio de sesión. Permiten acceder a la cuenta de la usuaria.
- **Comprobantes de transferencia** (nivel alto): se usan para confirmar pagos. Contienen nombre, alias o CBU y monto.
- **Nombre y punto de encuentro** (nivel medio): se usan en pedidos y entregas. Son datos personales y de ubicación de la clienta.
- **Historial de pedidos** (nivel medio): se ve en el panel de la clienta y de la encargada. Muestra qué compra cada persona.
- **Precios, stock y reportes de ventas** (nivel medio): se ven en el panel de la administradora. Es información interna del negocio.
