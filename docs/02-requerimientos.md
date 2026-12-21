# 02 - Requerimientos

## Requerimientos funcionales

| ID | Requerimiento | Trazabilidad |
|---|---|---|
| RF01 | El sistema debe permitir a la clienta registrarse e iniciar sesión. | P5 |
| RF02 | El sistema debe permitir a la clienta ver el catálogo de productos con su precio y disponibilidad. | P1, P2 |
| RF03 | El sistema debe permitir a la clienta filtrar productos por marca, categoría, tono y tipo de piel. | P7 |
| RF04 | El sistema debe permitir a la clienta realizar un pedido desde el carrito. | P3 |
| RF05 | El sistema debe impedir agregar al carrito productos sin stock. | P1 |
| RF06 | El sistema debe permitir a la clienta adjuntar el comprobante de transferencia de su pedido. | P5 |
| RF07 | El sistema debe permitir a la encargada confirmar el pago de un pedido. | P5 |
| RF08 | El sistema debe generar un comprobante de compra descargable para cada pedido pagado. | P5 |
| RF09 | El sistema debe descontar automáticamente el stock cuando un pedido se confirma como pagado. | P1 |
| RF10 | El sistema debe permitir a la encargada ver todos los pedidos y su estado (pendiente, pagado, entregado, cancelado). | P3, P5 |
| RF11 | El sistema debe permitir a la encargada registrar el punto de encuentro y la fecha de entrega de cada pedido. | P3 |
| RF12 | El sistema debe permitir a la clienta consultar el historial de sus pedidos. | P5 |
| RF13 | El sistema debe permitir a la administradora registrar y modificar productos con marca, categoría, tono, precio, stock y fecha de vencimiento. | P1, P2, P4 |
| RF14 | El sistema debe mostrar a la administradora una alerta cuando un producto esté a 30 días o menos de vencer. | P4 |
| RF15 | El sistema debe ocultar del catálogo los productos vencidos. | P4 |
| RF16 | El sistema debe mostrar una alerta cuando el stock de un producto sea menor a 5 unidades. | P1 |
| RF17 | El sistema debe generar reportes de productos más vendidos y de ventas por período. | P6 |
| RF18 | El sistema debe permitir a toda usuaria cerrar su sesión. | Sección 10 – Datos sensibles |
| RF19 | El sistema debe permitir a toda usuaria recuperar su contraseña mediante un enlace enviado a su mail. | Sección 10 – Datos sensibles |
| RF20 | El sistema debe permitir a la administradora crear las cuentas de las encargadas y asignar o modificar el rol de cada usuaria. | Sección 6 – Actores |

## Requerimientos no funcionales

| ID | Categoría | Requerimiento | Trazabilidad |
|---|---|---|---|
| RNF01 | Compatibilidad | El sistema debe adaptarse a pantallas de celular, tablet y computadora. | Sección 8 – Supuestos y restricciones |
| RNF02 | Compatibilidad | El sistema debe funcionar en las últimas versiones de Chrome, Safari y Firefox. | Sección 8 – Supuestos y restricciones |
| RNF03 | Rendimiento | El catálogo debe cargar en menos de 3 segundos con una conexión móvil estándar. | P7 |
| RNF04 | Rendimiento | El sistema debe registrar un pedido en menos de 3 segundos. | P3 |
| RNF05 | Rendimiento | El sistema debe soportar al menos 100 usuarias conectadas al mismo tiempo sin pérdida de rendimiento. | Sección 1 – Contexto |
| RNF06 | Rendimiento | El inicio de sesión debe completarse en menos de 3 segundos. | Buena práctica |
| RNF07 | Seguridad | Solo la administradora podrá asignar o modificar los permisos de acceso de las usuarias. | Sección 6 – Actores |
| RNF08 | Seguridad | Cada usuaria solo podrá acceder a las funciones de su rol (clienta, encargada o administradora). | Sección 6 – Actores |
| RNF09 | Seguridad | Las contraseñas deben almacenarse mediante un hash con sal (por ejemplo, bcrypt), nunca en texto plano. | Sección 10 – Datos sensibles |
| RNF10 | Usabilidad | Los mensajes de error deben indicar qué falló y cómo resolverlo, sin mostrar códigos técnicos. | Buena práctica |
| RNF11 | Usabilidad | Una usuaria nueva debe poder realizar un pedido en no más de 5 pasos desde el catálogo. | P7 |
| RNF12 | Disponibilidad | El sistema debe estar disponible las 24 horas, los 7 días de la semana, con un mínimo del 99 % de disponibilidad mensual. | Sección 1 – Contexto |
| RNF13 | Seguridad | La sesión debe cerrarse automáticamente tras 15 minutos de inactividad. | Buena práctica (OWASP) |
| RNF14 | Seguridad | Tras 5 intentos fallidos consecutivos de inicio de sesión, la cuenta debe bloquearse por 15 minutos. | Buena práctica (OWASP) |
| RNF15 | Seguridad | Las contraseñas deben tener al menos 8 caracteres e incluir letras y números. | Buena práctica (OWASP) |
| RNF16 | Seguridad | El sistema solo debe aceptar comprobantes en formato JPG, PNG o PDF, de hasta 5 MB. | Sección 10 – Datos sensibles |
| RNF17 | Seguridad | El sistema debe registrar fecha, usuaria y acción en cada confirmación de pago, cambio de precio o stock y cambio de permisos. | Sección 10 – Datos sensibles |
| RNF18 | Seguridad | Cada clienta solo debe poder acceder a sus propios pedidos y comprobantes. | Sección 10 – Datos sensibles |
| RNF19 | Seguridad | La comunicación entre el navegador y el sistema debe realizarse por HTTPS. | Sección 8 – Supuestos y restricciones |
| RNF20 | Seguridad | Los mensajes de inicio de sesión y recuperación de contraseña no deben revelar si un mail tiene cuenta registrada. | Buena práctica (OWASP) |
