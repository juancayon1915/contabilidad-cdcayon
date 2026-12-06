# Tesorería C.D. Cayón — web propia con Firebase

Carpeta lista para publicar. Se abre con una dirección tipo `https://TU-PROYECTO.web.app`, sin menús de Claude, con usuario y contraseña (o cuenta de Google) y solo para los correos que tú autorices.

Coste: el plan gratuito de Firebase (Spark) sobra para un club.

## 1. Crear el proyecto (5 min, en el navegador)
1. Entra en https://console.firebase.google.com con tu cuenta de Google y pulsa **Crear un proyecto** (por ejemplo `cayon-tesoreria`). Puedes desactivar Google Analytics.
2. **Compilación > Authentication > Comenzar**. En «Método de acceso» activa **Correo electrónico/contraseña** y **Google**.
3. **Compilación > Firestore Database > Crear base de datos**. Elige modo **producción** y la región `eur3 (europe-west)`.
4. **Configuración del proyecto (rueda dentada) > Tus apps > icono `</>` (Web)**. Ponle un nombre y registra la app. Copia el bloque `firebaseConfig` que te muestra.
5. Abre `public/firebase-config.js` y sustituye los `PEGA_AQUI` por esos valores.

## 2. Decidir quién puede entrar
1. Abre `firestore.rules` y cambia los correos de ejemplo por los de las personas autorizadas (el tuyo incluido).
2. En **Authentication > Usuarios > Añadir usuario**, crea cada cuenta con su correo y una contraseña. Quien entre con Google no necesita este paso, pero su correo sí debe estar en la lista de las reglas.

Cualquier correo que no esté en la lista de `firestore.rules` no puede leer ni escribir nada, aunque consiga crear una cuenta.

## 3. Publicar
Necesitas Node.js (https://nodejs.org). En una terminal, dentro de esta carpeta:

```
npm install -g firebase-tools
firebase login
firebase use --add        # elige tu proyecto
firebase deploy
```

Al terminar te dice la dirección (`Hosting URL`). Esa es la que usarás en cualquier ordenador. `firebase deploy` publica a la vez la web y las reglas.

Para dar o quitar acceso más adelante: edita la lista en `firestore.rules` y vuelve a ejecutar `firebase deploy --only firestore:rules` (o pega las reglas en Firestore > Reglas y pulsa Publicar).

## 4. Pasar tus datos actuales
1. En la versión de Claude, ve a **Copia de seguridad > Hacer copia de seguridad** y guarda el archivo `.json`.
2. Entra en la web nueva. Verás «Recupera tu copia»: elige el archivo y pulsa **Recuperar copia**.
3. Comprueba que los saldos y el Diario coinciden con la versión anterior antes de dar acceso a nadie más.

Haz la copia justo antes de pasar, y no sigas metiendo datos en la versión antigua después, porque no se sincronizan.

## Cambios respecto a la versión de Claude
- Ya no hay copia automática en Google Drive. Usa **Copia de seguridad** cada semana y guarda el archivo. Si quieres copias automáticas, Firebase las ofrece en el plan de pago (Blaze).
- Los botones «Enviar a Google Drive» se han quitado; sigue habiendo descarga de archivos e impresión.
- Todo lo demás (diario, socios, fútbol base, informes, arqueo, cierre de temporada) es el mismo código.
