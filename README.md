# Lean Mining Consulting — Sitio web

Sitio corporativo de **Lean Mining Consulting**, firma de consultoría minera especializada en planeación de minas subterráneas, optimización de procesos y metodología Lean aplicada al sector minero.

Construido con **React + Vite**, multi-idioma (español / inglés) y estilos con Tailwind CSS.

## Stack

- **React 19** + **Vite 7**
- **React Router 7** (SPA)
- **Tailwind CSS 3** + PostCSS + Autoprefixer
- **Framer Motion** (animaciones)
- **i18next / react-i18next** (i18n ES/EN)
- **Lenis** (scroll suave)

## Requisitos

- Node.js 18+ (probado con Node 24)
- npm 9+

## Instalación

```bash
npm install
```

## Scripts

```bash
npm run dev       # Servidor de desarrollo (http://localhost:5173)
npm run build     # Build de producción en dist/
npm run preview   # Previsualizar el build de producción
npm run lint      # Ejecutar ESLint
```

## Estructura

```
public/
  images/          Imágenes del sitio (hero, equipo, empresas, socios, etc.)
src/
  components/      Componentes por dominio (home, about, services, team, contact...)
  data/            Datos estáticos
  i18n/            Traducciones ES/EN
  pages/           Páginas de la aplicación
  router/          Configuración de rutas
  styles/          Estilos globales (Tailwind)
```

## Rutas

| Ruta | Página |
| --- | --- |
| `/` | Inicio |
| `/nosotros` | Nosotros |
| `/servicios` | Servicios |
| `/equipo` | Equipo |
| `/contacto` | Contacto |
| `/centro-contenido` | Centro de contenido |
| `/terminos` | Términos |
| `/privacidad` | Privacidad |

## Formulario de contacto

El formulario hace `POST` al endpoint configurado y, si no hay backend disponible
(por ejemplo en un hosting estático), abre el cliente de correo del usuario con el
mensaje prellenado.

Variables de entorno opcionales (crea un archivo `.env` basado en `.env.example`):

```bash
VITE_CONTACT_ENDPOINT=/api/contacto.php   # Endpoint que recibe el POST
VITE_CONTACT_EMAIL=contacto@leanmining-consulting.com  # Correo de respaldo (mailto)
```

Si tu backend espera otra URL, define `VITE_CONTACT_ENDPOINT`. Si no se define,
se usa `/api/contacto.php` y, ante cualquier fallo, el fallback `mailto:`.

## Despliegue

El proyecto genera una SPA en `dist/`. Recuerda configurar el rewrite de rutas
(todas las rutas a `index.html`) en el hosting:

- **Vercel / Netlify**: detección automática de Vite; añade una regla de rewrite `/* -> /index.html`.
- **GitHub Pages**: usa un `404.html` o una acción de despliegue con fallback SPA.
- **Servidor propio / PHP**: sube `dist/` y ubica tu backend (p. ej. `api/contacto.php`).

## Licencia

Todos los derechos reservados © Lean Mining Consulting.
