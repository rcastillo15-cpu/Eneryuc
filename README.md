# ENERYUC — Cotizador Solar

Sistema profesional de cotizaciones para paneles solares.

## Publicar en Vercel (5 minutos)

### Paso 1 — Subir a GitHub
1. Ve a [github.com](https://github.com) y crea una cuenta (si no tienes)
2. Clic en **"New repository"**
3. Nombre: `eneryuc-cotizador` → clic **"Create repository"**
4. Sube los archivos:
   - Arrastra toda la carpeta del proyecto a la página del repositorio
   - O usa GitHub Desktop (más fácil)

### Paso 2 — Publicar en Vercel
1. Ve a [vercel.com](https://vercel.com) y crea cuenta con tu GitHub
2. Clic **"Add New Project"**
3. Selecciona el repositorio `eneryuc-cotizador`
4. Vercel detecta automáticamente que es Vite/React
5. Clic **"Deploy"** — listo en ~1 minuto

Tu app quedará en: `https://eneryuc-cotizador.vercel.app`

### Dominio personalizado (opcional)
Si quieres `cotizador.eneryuc.mx`:
1. En Vercel → tu proyecto → **Settings → Domains**
2. Agrega tu dominio
3. Sigue las instrucciones para apuntar el DNS

## Desarrollo local

```bash
npm install
npm run dev
```

Abre http://localhost:5173

## Build para producción

```bash
npm run build
```
