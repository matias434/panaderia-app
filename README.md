# Módulo de pedidos de panadería

Aplicación web para cargar pedidos de reparto a revendedores y pedidos particulares con retiro en el local. Permite consultar pedidos por fecha, ver los pendientes y preparar las comandas para cocina.

Al cargar un pedido para retirar, Recepción solicita la sucursal: 25 de Mayo o Santa Rita. La sucursal queda guardada y se muestra en las comandas y en Secretaría.

Los productos se eligen del catálogo en Recepción, agrupados en Mayorista y Minorista (Dulce/Salado). Cada opción tiene su unidad o presentación definida para evitar errores de escritura y sumar unidades incompatibles. El catálogo se carga idempotentemente al iniciar el servidor; sus definiciones están en `src/config/catalogoProductos.js`. Las opciones retiradas o corregidas dejan de aparecer al reiniciar; los pedidos históricos conservan el nombre y la unidad con que se guardaron.

Desde Recepción se puede abrir e imprimir, para la fecha seleccionada, los pedidos agrupados por producto y unidad, con cantidad, destinatario, fecha, repartidor y total por grupo. No se hacen conversiones entre unidades.

Los pedidos pendientes de fechas anteriores dejan de aparecer en la lista de pendientes de Recepción al comenzar el día siguiente. Los pedidos se conservan y pueden consultarse seleccionando su fecha.

Desde Secretaría hay un único flujo de impresión por fecha: muestra todos los pedidos del día y permite imprimirlos juntos, cada uno con sus datos de creación, entrega, productos y descripciones.

Secretaría también avisa de los pedidos con fecha futura, agrupados por día y producto, con un acceso directo a los detalles e impresión de cada fecha.

Desde las tarjetas de pedido en Recepción se puede eliminar definitivamente un pedido con confirmación; también se eliminan sus renglones de detalle.

## Requisitos

- Node.js
- PostgreSQL

## Instalación local

1. Instalar las dependencias:

   ```sh
   npm install
   ```

2. Crear un archivo `.env` a partir de `.env.example` y configurar la conexión a PostgreSQL.

3. Crear o actualizar las tablas:

   ```sh
   npm run db:init
   ```

4. Iniciar la aplicación (inicializa o actualiza el esquema automáticamente antes de aceptar consultas):

   ```sh
   npm start
   ```

5. Abrir `http://localhost:3000`.

## Configuración

Se puede configurar la base mediante `DATABASE_URL`, o mediante las variables `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT` y `DB_NAME`. `PORT` es opcional; la aplicación usa el puerto 3000 por defecto. `SEED_DEMO_DATA` debe quedar en `false` en producción; solo ponerlo en `true` para cargar clientes y productos ficticios en una base local vacía.

No subir `.env` ni compartir sus valores. En plataformas de despliegue, configurar las variables en el panel de la plataforma.

## Acceso de proveedores

La pantalla móvil está en `/proveedor.html`. Cada repartidor inicia sesión con su nombre y un PIN individual de 4 a 12 dígitos. Configurar `PROVIDER_PIN_YONI`, `PROVIDER_PIN_ELSA` y `PROVIDER_PIN_MARCOS` en `.env` local o en las variables privadas de la plataforma. Los pedidos anteriores de Rodrigo se conservan con su nombre en el historial. Configurar también `PROVIDER_SESSION_SECRET` con un secreto aleatorio de al menos 32 caracteres; se puede generar con:

```sh
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

No usar los textos de ejemplo como PIN o secreto. La sesión dura 12 horas. El proveedor ve sus pedidos de reparto para hoy y atrasados, confirma entregas pendientes y registra cobros parciales solo en sus pedidos entregados y valorizados. Puede quitar manualmente de Mis envíos cualquier pedido propio ya entregado; el pedido y su historial de cobros se conservan para Secretaría. Los pedidos entregados y totalmente cobrados también dejan de mostrarse ocho horas después de la entrega. Los que tienen saldo o todavía no fueron valorizados siguen visibles hasta que se quiten manualmente.

La pantalla de Secretaría `/secretaria.html` requiere `SECRETARY_PIN` (4 a 12 dígitos) y `SECRETARY_SESSION_SECRET` (secreto aleatorio de al menos 32 caracteres, distinto del secreto de proveedores). Configurar ambos en `.env` o como variables privadas del servicio de Railway. La sesión dura 12 horas. Secretaría asigna el precio manualmente a cada producto de cada pedido, para permitir precios distintos entre compradores. Los precios quedan guardados en el detalle del pedido. El repartidor solo ve sus pedidos, confirma la entrega y registra uno o más pagos parciales por efectivo o Mercado Pago. El saldo mostrado corresponde únicamente al pedido/reparto actual; no incluye deudas anteriores. Un pedido con pagos registrados no se puede eliminar.

Recepción y las rutas de datos de la API requieren iniciar sesión con el PIN de Secretaría. La sesión dura 12 horas y se comparte entre Recepción y Secretaría en el mismo navegador. Las pantallas HTML pueden abrirse sin iniciar sesión, pero las operaciones y los datos quedan protegidos por el servidor. Las rutas móviles de proveedores requieren su propia sesión.

Generar un secreto de sesión con:

```sh
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

## Prueba en Railway

El proyecto incluye `railway.json`: Railway inicia con `npm start` y verifica `/health`, que comprueba también la conexión a PostgreSQL. El propio servidor crea o actualiza las tablas y comprueba la base seleccionada antes de empezar a aceptar consultas; si la inicialización falla, no arranca.

1. En Railway, crear un proyecto desde el repositorio privado `matias434/panaderia-app` y agregar un servicio PostgreSQL.
2. En el servicio de la aplicación, crear la variable `DATABASE_URL` como referencia a la variable `DATABASE_URL` del servicio PostgreSQL (`${{Postgres.DATABASE_URL}}`, usando el nombre real del servicio).
3. Configurar `PROVIDER_PIN_YONI`, `PROVIDER_PIN_ELSA`, `PROVIDER_PIN_MARCOS`, `PROVIDER_SESSION_SECRET`, `SECRETARY_PIN` y `SECRETARY_SESSION_SECRET` como variables privadas del servicio. Los secretos de proveedor y Secretaría deben ser distintos.
4. Generar un dominio desde Networking y abrir `/` para Recepción, `/proveedor.html` para el repartidor o `/secretaria.html` para Secretaría. Si el servicio usa un dominio público de Railway, el enlace no equivale a una contraseña: cualquier persona que lo conozca puede abrir la página, aunque las operaciones requieren las sesiones correspondientes.

Verificar el plan, los límites y el consumo vigentes en Railway antes de dejar los servicios activos.

## Inicialización de la base

`npm run db:init` crea las tablas que falten y agrega las columnas requeridas a una base existente; también se ejecuta automáticamente al iniciar la aplicación. Solo carga clientes y productos de ejemplo cuando `SEED_DEMO_DATA=true` y la tabla de clientes está vacía. En producción, mantenerlo en `false`; esto evita nuevas cargas de demostración, pero no borra los datos de prueba que ya existan. Los pedidos y clientes existentes en otra base de datos no se copian automáticamente. En los logs de inicio deben aparecer `Tablas creadas exitosamente` y `Base preparada`; si no aparecen, revisar la configuración del comando de inicio y la referencia `DATABASE_URL` del servicio.
