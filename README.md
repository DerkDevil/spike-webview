# A3 Web Component Webview

Webview mínimo en HTML que carga el Web Component `genie-component-general` siguiendo la guía de A3 Frontend. Permite parametrizar la invitación a través de la query string, por lo que se puede embeber con una URL simple.

## Estructura

- `index.html`: página autosuficiente que
  - lee `url` y `token` desde la query string,
  - carga el script remoto `demo.esm.js`,
  - inserta el `<genie-component-general>` y
  - muestra un log con los eventos `genieEventGeneral`.
- `preview.html`: maqueta simple que emula un WebView usando un iframe apuntando al despliegue en Vercel.

## Uso

1. Abre `index.html` en cualquier servidor estático (por ejemplo, usando la extensión Live Server o `npx serve .`).
2. Navega con los parámetros requeridos (`url` y `token`):

   ```text
   http://localhost:3000/index.html?url=https://enrolldev.idfactory.me/enroll?SubCustomer=YourSubCustomer&key=invitation-key&token=eyJhbGciOi...
   ```

3. El componente se renderiza dentro del contenedor principal; los eventos se ven en el panel derecho y en la consola del navegador.

### Vista previa tipo webview

Si quieres ver cómo se comporta el despliegue de Vercel dentro de un frame reducido, abre `preview.html`, ingresa la invitación y el token, y presiona “Actualizar vista”. El iframe cargará `https://spike-webview-opal.vercel.app/index.html?...` con esos parámetros.

## Notas

- Ambos parámetros (`url` y `token`) son obligatorios; si falta alguno la página mostrará un mensaje de error y no intentará montar el componente.
- El listener `genieEventGeneral` registra todo el payload para que puedas manejar el flujo de éxito o error desde tu WebView contenedor.
- Cambia la URL de script en `index.html` si necesitas apuntar a otro entorno que no sea el sandbox.
