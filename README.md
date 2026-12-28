# María Belén · stock y caja

App de stock, ventas, caja y compras para un local de venta al público. La app es `index.html`; `firebase-config.js` dice a qué base se conecta.

## Varias computadoras a la vez
Con Firebase configurado, todas ven los cambios en vivo. Cada computadora anota sus movimientos en su propio documento y el stock se calcula sumando todos, así dos ventas simultáneas no se pisan. Sin internet se sigue vendiendo y se sube al volver.

Se entra solo con el link del local, sin usuario ni contraseña: `.../maria-belen-stock/#k-CLAVE`. Se abre una vez por computadora y queda recordado. Quien tenga el link puede ver y cambiar todo.

La clave no está en este repo (es público): vive en las reglas publicadas en la consola de Firebase. Para cortar el acceso, se cambia la clave ahí y se mudan los datos al espacio nuevo. Sin la clave, la app no muestra nada.

Con `MB_FIREBASE = null` en `firebase-config.js`, la app funciona en modo prueba y guarda solo en ese navegador.

## Pendiente
Lectura de fotos por Worker (hoy solo dentro de Claude), facturación ARCA.
