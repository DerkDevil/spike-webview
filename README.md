# A3 Web Component Webview

Webview mínimo en HTML que carga el Web Component `genie-component-general` siguiendo la guía de A3 Frontend. Permite parametrizar la invitación a través de la query string, por lo que se puede embeber con una URL simple.

## Estructura

- `index.html`: página autosuficiente que
  - lee `url` y `token` desde la query string,
  - carga el script remoto `demo.esm.js`,
  - inserta el `<genie-component-general>` y
  - muestra un log con los eventos `genieEventGeneral`.

## Uso

1. Abre `index.html` en cualquier servidor estático (por ejemplo, usando la extensión Live Server o `npx serve .`).
2. Navega con los parámetros requeridos (solo `token` es obligatorio porque la URL de invitación tiene un valor por defecto para `GNBCOLOMBIA`):

   ```text
   http://localhost:3000/index.html?url=https://enrolldev.idfactory.me/enroll?SubCustomer=YourSubCustomer&key=invitation-key&token=eyJhbGciOi...
   ```

3. El componente se renderiza dentro del contenedor principal; los eventos se ven en el panel derecho y en la consola del navegador.

## Notas

- Si `token` falta, la página mostrará un mensaje de error y no intentará montar el componente; `url` se puede omitir si quieres usar la invitación de `GNBCOLOMBIA` que ya viene configurada en `index.html`.
- El listener `genieEventGeneral` registra todo el payload para que puedas manejar el flujo de éxito o error desde tu WebView contenedor.
- Cambia la URL de script en `index.html` si necesitas apuntar a otro entorno que no sea el sandbox.
