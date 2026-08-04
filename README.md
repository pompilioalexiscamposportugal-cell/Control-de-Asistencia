# Libreta de Control de Asistencia

Aplicación web de una sola página (HTML/CSS/JavaScript, sin backend) para llevar el
control de asistencia a clases presenciales de hasta **7 grupos** distintos en un
mismo archivo — pensada originalmente para la Maestría en Administración de Empresas
de la Universidad de Panamá, pero configurable para cualquier asignatura.

## Características

- Hasta 7 hojas de asistencia (grupos), cada una independiente.
- Datos generales editables por grupo: asignatura, carrera, año, semestre, profesor,
  código de asignatura, código de horario y aula.
- Importación de estudiantes (cédula y nombre) desde archivos **PDF, Excel
  (.xlsx/.xls) o Word (.docx)**, con detección automática y opción de editar,
  agregar o eliminar manualmente.
- Generación automática de columnas de clase a partir de una fecha de inicio, una
  fecha final y los días de la semana en que hay clase.
- Registro de asistencia con check (✓ = asistió) / cruz (✗ = no asistió), cálculo
  automático de asistencias, inasistencias, porcentaje de asistencia y "derecho a
  nota" (más del 50% de asistencia).
- Guardado automático en el navegador (localStorage) — no requiere servidor ni base
  de datos.
- Impresión / exportación a PDF de la hoja activa.

## Requisitos

Ninguno del lado del servidor. Es un sitio 100% estático: un solo archivo
`index.html` que carga sus propias librerías (SheetJS, Mammoth.js, PDF.js) desde
CDN públicos para leer los archivos de estudiantes.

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

## Importante sobre el almacenamiento de datos

Los datos de asistencia se guardan con `localStorage` **en el navegador de cada
usuario**, no en un servidor. Esto significa:

- Cada navegador/equipo guarda su propia copia de los datos.
- Si necesitas acceder a la misma información desde varios equipos, deberás usar
  siempre el mismo navegador en el mismo equipo, o exportar/imprimir los reportes
  que necesites conservar.
- Borrar el historial/datos de navegación del navegador puede eliminar la
  información guardada.

## Estructura del proyecto

```
.
├── index.html      # Aplicación completa (HTML + CSS + JS)
├── netlify.toml     # Configuración de despliegue para Netlify
├── vercel.json       # Configuración de despliegue para Vercel
├── .gitignore
└── README.md
```

## Licencia

Uso libre para fines educativos e institucionales.
