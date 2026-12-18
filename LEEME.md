# Solarium Balinés — Versión lista para GitHub Pages

Esta carpeta contiene **todo lo necesario** para subir la app directamente a GitHub y usarla desde el móvil o el ordenador **sin instalar nada y sin Google Apps Script**:

- `index.html` — La aplicación completa ya compilada (estilos + código + conexión directa a Firebase).
- `hero.jpg` — Foto del hotel y la piscina para la pantalla de inicio de sesión.
- `pool-map.jpeg` — Plano real de la piscina usado en la vista **Mapa Piscina**.
- `.nojekyll` — Archivo vacío para que GitHub Pages sirva los archivos directamente.

## Cómo publicarla en GitHub Pages (3 pasos)

1. **Crea un repositorio nuevo en GitHub** (público o privado si tu plan lo permite; el repositorio gratuito suele requerir *Public* para GitHub Pages).
2. **Sube los 4 archivos** que están dentro de esta carpeta (`index.html`, `hero.jpg`, `pool-map.jpeg` y `.nojekyll`) a la raíz del repositorio (*Add file → Upload files → Commit changes*).
3. **Activa GitHub Pages**:
   - Entra en **Settings → Pages**.
   - En *Source*, elige **Deploy from a branch**.
   - En *Branch*, elige **main** y carpeta **/ (root)**, y pulsa **Save**.
   - En 1 minuto tendrás tu enlace: `https://TU_USUARIO.github.io/NOMBRE_DEL_REPOSITORIO/`.

## Paso obligatorio en Firebase (para que funcione el botón de Google)

Para que Google permita iniciar sesión desde tu nueva dirección de GitHub Pages:

1. Entra en [Firebase Console](https://console.firebase.google.com/project/gen-lang-client-0677489318/authentication/settings).
2. Ve a **Authentication → Settings → Authorized domains**.
3. Pulsa **Add domain** y añade:
   ```
   TU_USUARIO.github.io
   ```
   *(sin `https://` y sin el nombre del repositorio)*.
4. Guarda. ¡Listo! Ya puedes abrir el enlace desde el móvil y pulsar **Iniciar sesión con Google**.

## Nota sobre seguridad

- `index.html` solo contiene la **configuración pública del cliente Firebase** (es normal en cualquier app web con Firebase). No incluye ninguna clave privada ni Service Account.
- El acceso a los datos sigue protegido por tus **reglas de Firestore** y por el inicio de sesión de Google verificado.
