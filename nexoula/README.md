# Conexión FACES ULA — Movimiento 13

Sitio web estático del Centro de Gestión Estudiantil de FACES ULA.

## 📁 Estructura del Proyecto

```
nexoula/
├── index.html          ← Página principal (único archivo requerido)
├── static/
│   ├── image_0.png.jpg ← Logo de Movimiento 13 (marca de agua + navbar)
│   └── banner_faces.jpg← Imagen de fondo del hero (opcional)
└── README.md
```

## 🖼️ Imágenes Necesarias

Coloca tus imágenes en la carpeta `static/`:

- **`static/image_0.png.jpg`** → Logo de Movimiento 13 (se usa en el navbar y como marca de agua de fondo). Descárgala desde PythonAnywhere o usa tu imagen original.
- **`static/banner_faces.jpg`** → Imagen de fondo del encabezado (hero section). Si no la tienes, el fondo se verá de color oscuro igualmente.

## 🚀 Opciones de Hosting Gratuito

### Opción 1: GitHub Pages (Recomendado)
1. Crea un repositorio en [GitHub](https://github.com)
2. Sube todos los archivos del proyecto
3. Ve a **Settings → Pages**
4. En "Source", selecciona la rama `main` y carpeta `/(root)`
5. ¡Tu sitio estará en `https://tuusuario.github.io/nombre-repo/` en minutos!

### Opción 2: Netlify (Más fácil)
1. Ve a [netlify.com](https://netlify.com) y regístrate
2. Arrastra y suelta la carpeta del proyecto en el panel
3. ¡Listo! Te dará una URL automática y puedes conectar un dominio

### Opción 3: Vercel
1. Ve a [vercel.com](https://vercel.com) y regístrate con GitHub
2. Importa tu repositorio
3. Vercel detecta automáticamente que es un sitio estático

### Opción 4: Cloudflare Pages
1. Ve a [pages.cloudflare.com](https://pages.cloudflare.com)
2. Conecta tu repositorio de GitHub
3. Deploy automático en cada cambio

## 🌐 Dominio Personalizado

Todos los servicios anteriores permiten agregar un dominio personalizado gratuitamente.

## 📝 Notas

- El sitio es **100% estático** (solo HTML, CSS y JS) → No necesita servidor Python ni base de datos
- Funciona sin conexión a internet solo si tienes las imágenes locales; Bootstrap, Fonts y Material Icons se cargan desde CDN
- Para modificar links o contenido, edita directamente `index.html`
