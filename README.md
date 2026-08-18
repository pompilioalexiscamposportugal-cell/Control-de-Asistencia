# Libreta de Control de Asistencia

Aplicación web de una sola página (HTML/CSS/JavaScript) para llevar el control de
asistencia a clases presenciales de hasta **7 grupos** distintos en un mismo
archivo — pensada originalmente para la Maestría en Administración de Empresas de
la Universidad de Panamá, pero configurable para cualquier asignatura.

## ⚠️ Importante: activa la sincronización en la nube antes de usarla en varios dispositivos

Por defecto, si abres `index.html` sin configurar nada, los datos se guardan
**solo en el navegador de cada equipo** (con `localStorage`). Esto significa que
si entras desde Chrome en la oficina y desde Edge en casa, cada uno mostrará
información distinta.

Para que **todos los dispositivos vean y editen la misma información**, esta
aplicación puede conectarse a una base de datos gratuita en la nube (Firebase
Firestore, de Google). Configúrala siguiendo los pasos de abajo **antes** de
desplegar el sitio — toma unos 5 minutos y no requiere tarjeta de crédito.

### Paso a paso (una sola vez)

1. Ve a **https://console.firebase.google.com** e inicia sesión con una cuenta
   de Google.
2. Haz clic en **"Crear un proyecto"**, ponle un nombre (por ejemplo
   `libreta-asistencia`) y termina el asistente (puedes desactivar Google
   Analytics, no se necesita).
3. En el menú lateral izquierdo entra a **Compilación (Build) → Firestore
   Database → Crear base de datos**. Elige **modo de prueba** para empezar
   rápido (más abajo se explica cómo protegerla mejor).
4. Ve a **Configuración del proyecto** (ícono de engranaje, arriba a la
   izquierda) → pestaña **General** → sección **"Tus apps"** → haz clic en el
   ícono **`</>`** (Web) → ponle un apodo a la app → **Registrar app**.
5. Firebase te mostrará un bloque de código con un objeto llamado
   `firebaseConfig`, similar a este:

   ```js
   const firebaseConfig = {
     apiKey: "AIzaSy...........",
     authDomain: "libreta-asistencia-xxxx.firebaseapp.com",
     projectId: "libreta-asistencia-xxxx",
     storageBucket: "libreta-asistencia-xxxx.appspot.com",
     messagingSenderId: "123456789012",
     appId: "1:123456789012:web:abcdef123456"
   };
   ```

6. Abre el archivo `index.html` de este repositorio con cualquier editor de
   texto (Bloc de notas, VS Code, etc.), busca el bloque `FIREBASE_CONFIG`
   cerca del inicio del archivo, y **reemplaza los valores de ejemplo por los
   tuyos** (copiados del paso 5). Guarda el archivo.
7. Sube el archivo actualizado a tu repositorio de GitHub (reemplazando el
   anterior) y vuelve a desplegar en Netlify/Vercel/GitHub Pages (si ya estaba
   conectado, el despliegue se actualiza solo al hacer `git push`).

Listo. A partir de ahí, cualquier persona que abra el enlace de tu sitio verá y
podrá editar la misma información, y el botón **"Actualizar desde la nube"**
permite traer los cambios más recientes hechos desde otro dispositivo.

### Reglas de seguridad recomendadas

El "modo de prueba" de Firestore deja la base de datos abierta por 30 días y
luego se bloquea. Para dejarla funcionando de forma permanente y sencilla (sin
usuarios ni contraseñas), ve a **Firestore Database → Reglas** y pega esto:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /libretas_asistencia/{docId} {
      allow read, write: if true;
    }
  }
}
```

**Ten en cuenta:** con esta regla, cualquier persona que conozca la URL de tu
sitio publicado podría, en teoría, editar los datos (no solo verlos), ya que no
hay un sistema de usuarios/contraseñas. Para el uso normal de un profesor
compartiendo el enlace únicamente con su equipo de trabajo esto suele ser
suficiente, pero si necesitas protección adicional (usuario y contraseña,
lectura pública mas no edición, etc.) se puede agregar Firebase Authentication;
avísame si llegas a necesitarlo y lo configuramos.

### Si prefieres no usar la nube: copia de respaldo manual (sin configurar nada)

Si no tienes experiencia técnica y no quieres crear una cuenta de Firebase, la
aplicación incluye una forma sencilla de mover la información entre
dispositivos, sin tocar código ni configurar nada:

1. En el equipo donde tienes la información actualizada, presiona
   **"Descargar copia (respaldo)"**. Se descargará un archivo `.json`.
2. Envíate ese archivo al otro dispositivo (por correo, WhatsApp, USB, Google
   Drive, como prefieras — es un archivo normal, como un Word o un PDF).
3. En el otro dispositivo, abre la aplicación y presiona **"Abrir copia
   (respaldo)"** (o, si es la primera vez que abres la app ahí, el botón
   **"Abrir copia de respaldo"** en la pantalla inicial) y selecciona el
   archivo que te enviaste.

Esto no sincroniza en tiempo real como Firebase, pero te permite tener la
misma información en cualquier equipo sin necesidad de cuentas ni
configuración técnica. Es buena idea descargar una copia de respaldo
periódicamente de todas formas, incluso si usas Firebase.

## Características

- Hasta 7 hojas de asistencia (grupos), cada una independiente.
- Datos generales editables por grupo: asignatura, carrera, año, semestre,
  profesor, código de asignatura, código de horario y aula.
- Importación de estudiantes (cédula y nombre) desde archivos **PDF, Excel
  (.xlsx/.xls) o Word (.docx)**, con detección automática y opción de editar,
  agregar o eliminar manualmente.
- Generación automática de columnas de clase a partir de una fecha de inicio,
  una fecha final y los días de la semana en que hay clase.
- Registro de asistencia con check (✓ = asistió) / cruz (✗ = no asistió),
  cálculo automático de asistencias, inasistencias, porcentaje de asistencia y
  "derecho a nota" (más del 50% de asistencia).
- **Sincronización en la nube (opcional, vía Firebase Firestore)** para que la
  misma información esté disponible en cualquier dispositivo, más una copia
  local automática de respaldo por si se pierde la conexión.
- Impresión / exportación a PDF de la hoja activa.

## Requisitos

Ninguno del lado del servidor. Es un sitio 100% estático: un solo archivo
`index.html` que carga sus propias librerías (Firebase, SheetJS, Mammoth.js,
PDF.js) desde CDN públicos.

## Uso local

Simplemente abre `index.html` en cualquier navegador moderno (Chrome, Edge,
Firefox). No necesitas instalar nada.

```bash
# opcional: servirlo localmente
npx serve .
```

## Despliegue en Netlify

1. Sube este repositorio a GitHub.
2. En Netlify: **Add new site → Import an existing project** y selecciona el
   repositorio.
3. Build command: (dejar vacío)
4. Publish directory: `.` (la raíz del repositorio)
5. Deploy site.

El archivo `netlify.toml` incluido ya trae esta configuración lista.

## Despliegue en Vercel

1. Sube este repositorio a GitHub.
2. En Vercel: **Add New → Project** y selecciona el repositorio.
3. Framework Preset: **Other**.
4. Build Command: (dejar vacío) — Output Directory: `.`
5. Deploy.

El archivo `vercel.json` incluido ya trae esta configuración lista.

## Despliegue en GitHub Pages

1. Sube este repositorio a GitHub.
2. Ve a **Settings → Pages**.
3. En "Source" selecciona la rama principal (`main`) y la carpeta `/ (root)`.
4. Guarda. El sitio quedará disponible en `https://<usuario>.github.io/<repo>/`.

## Estructura del proyecto

```
.
├── index.html         # Aplicación completa (HTML + CSS + JS)
├── firestore.rules    # Reglas de seguridad de ejemplo para Firestore
├── netlify.toml       # Configuración de despliegue para Netlify
├── vercel.json        # Configuración de despliegue para Vercel
├── .gitignore
└── README.md
```

## Licencia

Uso libre para fines educativos e institucionales.
