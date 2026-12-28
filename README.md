# María Belén · stock y caja

App de stock, ventas, caja y compras para un local de venta al público. La app es `index.html`; `firebase-config.js` dice a qué base se conecta.

## Varias computadoras a la vez
Con Firebase configurado, todas ven los cambios en vivo. Cada computadora anota sus movimientos en su propio documento y el stock se calcula sumando todos, así dos ventas simultáneas no se pisan. Sin internet se sigue vendiendo y se sube al volver.

Para activarlo:
1. Crear el proyecto en Firebase, con Firestore en `southamerica-east1`.
2. Authentication: activar Email/contraseña y crear los usuarios del local.
3. Poner esos emails en `firestore.rules` y publicar las reglas.
4. Pegar la configuración web en `firebase-config.js`.

Mientras `MB_FIREBASE` sea `null`, funciona en modo prueba: guarda solo en ese navegador.

## Pendiente
Lectura de fotos por Worker (hoy solo dentro de Claude), facturación ARCA.
