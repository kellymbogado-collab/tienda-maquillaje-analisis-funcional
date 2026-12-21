# 03 - Historias de usuario

Cada historia incluye sus criterios de aceptación, su prioridad y la trazabilidad con los requerimientos (ver `02-requerimientos.md`).

| Historia | Actor | Título | Prioridad |
|---|---|---|---|
| HU01 | Clienta | Registrarse e iniciar sesión | Alta |
| HU02 | Clienta | Ver y filtrar el catálogo | Alta |
| HU03 | Clienta | Realizar un pedido | Alta |
| HU04 | Clienta | Adjuntar el comprobante de transferencia | Alta |
| HU05 | Clienta | Ver historial y descargar comprobantes | Media |
| HU06 | Encargada | Gestionar pedidos y confirmar pagos | Alta |
| HU07 | Encargada | Registrar punto de encuentro y fecha de entrega | Media |
| HU08 | Administradora | Cargar y modificar productos | Alta |
| HU09 | Administradora | Recibir alertas de vencimiento y stock bajo | Alta |
| HU10 | Administradora | Ver reportes de ventas | Media |
| HU11 | Todas | Cerrar sesión y recuperar contraseña | Media |
| HU12 | Administradora | Gestionar usuarias y roles | Media |

---

## Clienta

### HU01 - Registrarse e iniciar sesión

**Como** clienta **quiero** registrarme e iniciar sesión **para** poder ver mis pedidos y sus comprobantes.

**Criterios de aceptación:**
- *Dado* que completo mi nombre, mail y contraseña, *cuando* me registro, *entonces* se crea mi cuenta y puedo iniciar sesión.
- *Dado* que ya tengo una cuenta, *cuando* ingreso mi mail y contraseña correctos, *entonces* accedo a mi perfil.
- *Dado* que ingreso una contraseña incorrecta, *cuando* intento iniciar sesión, *entonces* el sistema no me deja entrar y muestra "Mail o contraseña incorrectos".
- *Dado* que intento registrarme con un mail que ya existe, *cuando* confirmo el registro, *entonces* el sistema muestra "Este mail ya está registrado".
- *Dado* que elijo una contraseña de menos de 8 caracteres o sin números, *cuando* me registro, *entonces* el sistema no la acepta e indica los requisitos.
- *Dado* que fallé 5 veces seguidas, *cuando* intento iniciar sesión otra vez, *entonces* la cuenta se bloquea por 15 minutos y muestra "Cuenta bloqueada temporalmente. Intentá más tarde".
- *Dado* que pasaron 15 minutos sin actividad, *cuando* intento hacer una acción, *entonces* el sistema cierra mi sesión y me pide iniciar sesión de nuevo.

**Prioridad:** Alta
**Trazabilidad:** RF01, RNF13, RNF14, RNF15

### HU02 - Ver y filtrar el catálogo

**Como** clienta **quiero** ver el catálogo y filtrar productos por marca, categoría, tono y tipo de piel **para** encontrar rápido lo que me sirve sin tener que consultar por mensaje.

**Criterios de aceptación:**
- *Dado* que ingreso al catálogo, *cuando* se carga la página, *entonces* veo los productos disponibles con su precio.
- *Dado* que estoy en el catálogo, *cuando* elijo el filtro "piel grasa", *entonces* solo veo productos aptos para piel grasa.
- *Dado* que aplico filtros que no coinciden con ningún producto, *cuando* se actualiza el catálogo, *entonces* veo el mensaje "No encontramos productos con esos filtros".

**Prioridad:** Alta
**Trazabilidad:** RF02, RF03

### HU03 - Realizar un pedido

**Como** clienta **quiero** agregar productos al carrito y hacer mi pedido **para** comprar de forma rápida y tener la seguridad de que mi pedido quedó registrado.

**Criterios de aceptación:**
- *Dado* que tengo productos en el carrito, *cuando* toco "Hacer pedido", *entonces* el pedido queda registrado como "pendiente".
- *Dado* que un producto no tiene stock, *cuando* intento agregarlo al carrito, *entonces* el sistema no lo permite y muestra "Sin stock".

**Prioridad:** Alta
**Trazabilidad:** RF04, RF05

### HU04 - Adjuntar el comprobante de transferencia

**Como** clienta **quiero** adjuntar el comprobante de transferencia de mi pedido **para** que la encargada pueda confirmar mi pago sin malentendidos ni demoras.

**Criterios de aceptación:**
- *Dado* que tengo un pedido pendiente, *cuando* adjunto el comprobante en formato imagen o PDF, *entonces* el comprobante queda guardado en el pedido y la encargada puede verlo.
- *Dado* que intento adjuntar un archivo de otro formato (por ejemplo, un video), *cuando* lo subo, *entonces* el sistema no lo acepta y muestra "Formato no válido. Subí una imagen o un PDF".
- *Dado* que adjunto un archivo de más de 5 MB, *cuando* lo subo, *entonces* el sistema no lo acepta y muestra "El archivo supera los 5 MB".
- *Dado* que mi pedido ya está pagado, *cuando* ingreso al pedido, *entonces* ya no aparece la opción de adjuntar comprobante.

**Prioridad:** Alta
**Trazabilidad:** RF06, RNF16

### HU05 - Ver historial y descargar comprobantes

**Como** clienta **quiero** ver mi historial de pedidos y descargar el comprobante de compra **para** tener un respaldo de lo que pagué.

**Criterios de aceptación:**
- *Dado* que inicié sesión, *cuando* ingreso a "Mis pedidos", *entonces* veo mis pedidos anteriores con su fecha, productos, total y estado.
- *Dado* que un pedido está pagado, *cuando* toco "Descargar comprobante", *entonces* se descarga un PDF con el detalle de la compra.
- *Dado* que un pedido todavía está pendiente de pago, *cuando* lo veo en el historial, *entonces* no aparece la opción de descargar comprobante.
- *Dado* que todavía no hice ningún pedido, *cuando* ingreso a "Mis pedidos", *entonces* veo el mensaje "Todavía no realizaste pedidos".
- *Dado* que intento acceder a un pedido que no es mío (por ejemplo, modificando el enlace), *cuando* lo abro, *entonces* el sistema no me lo muestra y me indica que no tengo acceso.

**Prioridad:** Media
**Trazabilidad:** RF08, RF12, RNF18

---

## Encargada

### HU06 - Gestionar pedidos y confirmar pagos

**Como** encargada **quiero** ver los pedidos y confirmar sus pagos **para** llevar un seguimiento de lo que se vende y de lo que queda en stock.

**Criterios de aceptación:**
- *Dado* que hay pedidos registrados, *cuando* ingreso al panel de pedidos, *entonces* veo cada pedido con su estado (pendiente, pagado, entregado o cancelado).
- *Dado* que un pedido tiene el comprobante adjunto, *cuando* confirmo el pago, *entonces* el pedido pasa a "pagado" y el stock de sus productos se descuenta automáticamente.
- *Dado* que un pedido no tiene comprobante adjunto, *cuando* intento confirmar el pago, *entonces* el sistema no lo permite y muestra "Falta el comprobante de pago".
- *Dado* que soy clienta, *cuando* intento entrar al panel de pedidos de la encargada, *entonces* el sistema no me lo permite.
- *Dado* que confirmo un pago, *cuando* se guarda, *entonces* queda registrado quién lo confirmó y cuándo.

**Prioridad:** Alta
**Trazabilidad:** RF07, RF09, RF10, RNF08, RNF17

### HU07 - Registrar punto de encuentro y fecha de entrega

**Como** encargada **quiero** registrar el punto de encuentro y la fecha de entrega de cada pedido **para** organizar mis entregas y no olvidarme de ninguna.

**Criterios de aceptación:**
- *Dado* que un pedido está pagado, *cuando* registro el punto de encuentro y la fecha, *entonces* esos datos quedan guardados en el pedido.
- *Dado* que tengo entregas registradas, *cuando* ingreso al panel de pedidos, *entonces* veo las entregas ordenadas por fecha.
- *Dado* que completo la entrega, *cuando* marco el pedido como entregado, *entonces* su estado cambia a "entregado".
- *Dado* que intento registrar una fecha anterior a hoy, *cuando* guardo, *entonces* el sistema no lo permite y muestra "La fecha de entrega no puede ser anterior a hoy".

**Prioridad:** Media
**Trazabilidad:** RF10, RF11

---

## Administradora

### HU08 - Cargar y modificar productos

**Como** administradora **quiero** cargar y modificar productos con su precio, stock y fecha de vencimiento **para** que el catálogo muestre siempre información actualizada.

**Criterios de aceptación:**
- *Dado* que completo todos los datos de un producto, *cuando* lo guardo, *entonces* aparece en el catálogo.
- *Dado* que modifico el precio de un producto, *cuando* guardo el cambio, *entonces* el catálogo muestra el nuevo precio.
- *Dado* que dejo vacío un dato obligatorio (por ejemplo, el precio), *cuando* intento guardar, *entonces* el sistema no lo permite e indica qué dato falta.
- *Dado* que soy clienta o encargada, *cuando* intento modificar un producto o un precio, *entonces* el sistema no lo permite.
- *Dado* que modifico el precio o el stock de un producto, *cuando* guardo el cambio, *entonces* queda registrado quién lo hizo y cuándo.

**Prioridad:** Alta
**Trazabilidad:** RF13, RNF08, RNF17

### HU09 - Recibir alertas de vencimiento y stock bajo

**Como** administradora **quiero** recibir alertas de productos próximos a vencer y con stock bajo **para** no vender productos vencidos y reponer a tiempo.

**Criterios de aceptación:**
- *Dado* que un producto vence en 30 días o menos, *cuando* ingreso al sistema, *entonces* veo una alerta con el producto y su fecha de vencimiento.
- *Dado* que un producto tiene menos de 5 unidades, *cuando* ingreso al sistema, *entonces* veo una alerta de stock bajo.
- *Dado* que un producto ya está vencido, *cuando* una clienta navega el catálogo, *entonces* ese producto no aparece.

**Prioridad:** Alta
**Trazabilidad:** RF14, RF15, RF16

### HU10 - Ver reportes de ventas

**Como** administradora **quiero** ver reportes de los productos más vendidos y de las ventas por período **para** decidir qué productos comprar.

**Criterios de aceptación:**
- *Dado* que hay ventas registradas, *cuando* elijo un período (por ejemplo, el último mes), *entonces* veo el total vendido y los productos más vendidos.
- *Dado* que no hay ventas en el período elegido, *cuando* genero el reporte, *entonces* veo el mensaje "No hay ventas en este período".

**Prioridad:** Media
**Trazabilidad:** RF17

### HU12 - Gestionar usuarias y roles

**Como** administradora **quiero** crear las cuentas de las encargadas y asignar o cambiar el rol de cada usuaria **para** controlar quién puede acceder a qué funciones del sistema.

**Criterios de aceptación:**
- *Dado* que ingreso al panel de usuarias, *cuando* creo una cuenta con nombre, mail y rol "encargada", *entonces* la cuenta queda creada y la usuaria puede iniciar sesión.
- *Dado* que quiero cambiar el rol de una usuaria, *cuando* guardo el cambio, *entonces* sus permisos se actualizan y queda registrado quién lo hizo y cuándo.
- *Dado* que soy encargada o clienta, *cuando* intento entrar al panel de usuarias, *entonces* el sistema no me lo permite.
- *Dado* que intento crear una cuenta con un mail ya registrado, *cuando* guardo, *entonces* el sistema muestra "Este mail ya está registrado".

**Prioridad:** Media
**Trazabilidad:** RF20, RNF07, RNF08, RNF17

---

## Todas las usuarias

### HU11 - Cerrar sesión y recuperar contraseña

**Como** usuaria **quiero** cerrar mi sesión y recuperar mi contraseña si la olvido **para** proteger mi cuenta y no perder el acceso a mis pedidos.

**Criterios de aceptación:**
- *Dado* que inicié sesión, *cuando* toco "Cerrar sesión", *entonces* mi sesión se cierra y vuelvo a la pantalla de inicio.
- *Dado* que olvidé mi contraseña, *cuando* pido recuperarla con mi mail registrado, *entonces* recibo un enlace para crear una nueva.
- *Dado* que pido recuperar la contraseña con un mail que no tiene cuenta, *cuando* envío el pedido, *entonces* el sistema muestra el mismo mensaje que si existiera ("Si el mail está registrado, te enviamos un enlace").

**Prioridad:** Media
**Trazabilidad:** RF18, RF19, RNF20
