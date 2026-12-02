# Facturación API

API REST v1 para solicitar CAE y consultar comprobantes electrónicos de CUIT autorizados. La [referencia navegable](https://fponce96.github.io/facturacion-api-docs/) y el [contrato OpenAPI 3.1](openapi.json) se publican desde la misma fuente.

1. Solicitá al administrador una API Key, la URL del despliegue y permisos `read`, `issue` o `pdf` para cada CUIT necesario.
2. Enviá `Authorization: Bearer <api-key>` en cada consulta. Guardá la clave en un gestor de secretos del lado servidor.
3. Para el selector de CUIT emisor, llamá a `GET /api/v1/companies` con esa misma clave. Recibís los CUIT y razones sociales autorizados para emitir. Si hay más páginas, enviá `nextCursor` como `cursor`. Para el selector de puntos del CUIT elegido, consultá `GET /api/v1/companies/{cuit}/fiscal-parameters/points-of-sale` y usá los registros de `items` con `selectable: true`. Enviá su `Nro` como número en `pointOfSale`. La API acepta el punto confirmado por ARCA sin alta local previa y aplica las restricciones administrativas que existan.
4. Enviá un JSON como [el ejemplo ficticio](invoice.example.json) a `POST /api/v1/invoices` con `Content-Type: application/json` y una `Idempotency-Key` única generada por el CRM. La API reserva el próximo número de la serie a partir del último autorizado por ARCA. El HTTP 201 incluye número fiscal y CAE. Guardá el UID y los datos fiscales devueltos.
5. Si recibís 202, consultá la URL de estado. Si se interrumpe el POST, repetilo con la misma clave y el mismo cuerpo. Un cambio de cuerpo con la misma clave devuelve 409.
6. Generá la representación a partir del snapshot, CAE, vencimiento y URL del QR fiscal. Para solicitar un PDF al servidor, creá un trabajo, consultá su estado y descargalo antes de expirar.

Un 422 puede contener un problema de validación o un comprobante rechazado con los códigos fiscales. Un 429 indica que debés aplicar la espera de `Retry-After`. Al listar, conservá los filtros al continuar con `nextCursor`. El rol administrativo requiere credenciales propias. Para rotar una API Key, generá otra, reemplazala en el consumidor y revocá la anterior.

Los ejemplos tienen valores ficticios. La URL base del API la entrega el operador. GitHub Pages publica la referencia, y la interacción se realiza contra el despliegue autorizado.

Fuentes oficiales de ARCA para [WSAA](https://www.arca.gob.ar/ws/documentacion/wsaa.asp), [WSFEv1](https://www.arca.gob.ar/ws/documentacion/ws-factura-electronica.asp) y [QR fiscal](https://www.arca.gob.ar/fe/qr/documentos/QRespecificaciones.pdf).

## Autenticación fiscal administrada

La autenticación de consumidores sigue usando API Keys por aplicación. El administrador configura por separado cómo se autentica cada CUIT ante ARCA.

- `CENTRAL_DELEGATED` asocia el CUIT representado con una identidad central del mismo ambiente y una delegación del servicio `wsfe`. Un mismo titular puede representar varios CUIT. Los permisos, puntos de venta y secuencias siguen asociados a cada representado.
- `INDIVIDUAL` utiliza un certificado cuyo titular coincide con el CUIT emisor. El endpoint de certificado por empresa es un atajo para esta modalidad.

Registrá la identidad y su certificado bajo `/api/v1/admin/arca/identities`. Configurá la empresa mediante `PUT /api/v1/admin/companies/{cuit}/fiscal-auth/{environment}/wsfe`. En modalidad central, completá el trámite oficial, registrá el vínculo en `/delegation` y ejecutá `POST …/verify`. `GET` sobre la configuración muestra la última comprobación y el vencimiento. Usá `/verify` para actualizar la comprobación. La revocación local bloquea el representado inmediatamente. La revocación oficial se gestiona en el portal de ARCA.

Para homologación usá [WSASS](https://www.arca.gob.ar/ws/WSASS/html/crearautorizacion.html). En producción aplicá el [procedimiento de delegación de ARCA](https://www.arca.gob.ar/ws/WSAA/ADMINREL.DelegarWS.pdf).

Si la operación queda `uncertain`, mantené el UID y la clave de idempotencia y consultá el estado. Al corregir un rechazo terminal, usá una clave nueva. El objeto `data` contiene el snapshot con los datos registrales del emisor congelados al recibir la solicitud.
