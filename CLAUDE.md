# CLAUDE.md — noted-frontend

Frontend de **Noted** en Angular, instalable como PWA en el iPhone.

- El producto está en `../noted-backend/docs/PRD.md` y las reglas generales de trabajo en el `CLAUDE.md` de la carpeta raíz del workspace. **Abre Claude Code en la carpeta raíz** (`noted/`), no dentro de este repo, para tener acceso a los dos.
- La API la define el repo hermano `../noted-backend`. **Antes de llamar a un endpoint, lee su controlador y sus DTOs.** No inventes endpoints ni campos. Si falta algo en la API, se hace primero en el backend.
- Davi conoce Angular menos que Spring: en las PR explica las decisiones de Angular (por qué un signal, por qué un guard, etc.).

## Stack

- Angular estable actual: componentes standalone, signals y el nuevo control flow (`@if`, `@for`).
- PWA con `@angular/pwa`: manifiesto con nombre **Noted**, icono y colores de la paleta, y pantalla completa en iOS.
- SCSS.
- Tests: los que genera Angular por defecto, más los de servicios, guards, interceptor y cualquier lógica de presentación no trivial.

## Estructura y convenciones

- Un servicio por recurso (`AuthService`, `PlanService`, `LibroService`…) que habla con la API. **Los componentes no llaman a `HttpClient` directamente.**
- **Siempre rutas relativas `/api/...`.** En local, `proxy.conf.json` las reenvía a `http://localhost:8080`, y en producción lo hace el rewrite de `vercel.json`. Nunca escribas la URL de Render en el código.
- Las fechas llegan como `YYYY-MM-DD` y ya calculadas por el backend. **No repitas la lógica del plan elástico en el frontend.**

## Autenticación

- El access token se guarda **solo en memoria** (un signal en `AuthService`), nunca en `localStorage` ni en `sessionStorage`.
- El refresh token va en una cookie `HttpOnly` que el navegador gestiona solo. Las peticiones a `/api/auth/*` se envían con credenciales.
- Al arrancar la app: primero `GET /api/health` mostrando "Preparando tu plan…" (arranque en frío de Render) y después `POST /api/auth/refresh` para recuperar la sesión.
- **Interceptor HTTP:** añade el token. Ante un 401, refresca una sola vez y repite la petición; si vuelve a fallar, va al login guardando la URL de vuelta. Ante un 403 `cambio-password-requerido`, va a la pantalla obligatoria de cambio de contraseña.
- Guards: `authGuard` para las rutas privadas y `adminGuard` (rol `ADMIN`), que manda a `/403`.

## Errores

- Rutas propias `/403` y `/404`, con el diseño de la app y un botón para volver a Hoy. La ruta comodín `**` lleva a `/404`. Funcionan también sin sesión.
- Traducción de los códigos de la API según la tabla del PRD (apartado 6, "Errores"): 404 lleva a `/404`, 403 a `/403`, 400 y 409 se muestran junto al campo o en un aviso, 429 muestra cuánto esperar (`Retry-After`), y 500 o sin red muestran un aviso con botón de reintentar.
- El usuario nunca ve una pantalla en blanco ni un mensaje técnico.

## Diseño

- Paleta "papel y tinta" con el **granate** reservado para lo importante. Valores en las variables de color del [Figma](https://www.figma.com/design/ekTUJ9jmGE7V72h8BNrSjS/read-) (las pantallas se diseñaron para la versión Flutter; la estructura sigue valiendo).
- Colores y tipografía como **variables CSS** en un único fichero de tema. Ningún color escrito a mano en un componente.
- **Source Sans 3** (Regular, Medium y SemiBold) para el texto y **Literata Medium** para los títulos, servidas desde el propio proyecto, no desde un CDN.
- Mobile first: zonas táctiles de al menos 44×44 px, texto secundario de al menos 12 px y estados siempre con texto e icono, nunca solo con color.

## Despliegue

- **Vercel**, con despliegue automático desde `main`. `vercel.json` incluye el rewrite de `/api/*` a la URL del backend en Render y el fallback de rutas a `index.html`.

## Comandos

> Corrige esta sección en cuanto exista el esqueleto.

```bash
npm install
npm start        # ng serve con proxy.conf.json → http://localhost:4200
npm test
npm run build
```
