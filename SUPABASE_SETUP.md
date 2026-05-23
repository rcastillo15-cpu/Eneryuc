# 🗄️ Guía de configuración — Base de datos Supabase

## Paso 1 — Crear cuenta en Supabase

1. Ve a **[supabase.com](https://supabase.com)** → clic **"Start your project"**
2. Inicia sesión con tu cuenta de **GitHub** o **Gmail**
3. Clic **"New Project"**
4. Llena los datos:
   - **Name:** eneryuc-cotizador
   - **Database Password:** elige una contraseña segura (guárdala)
   - **Region:** US East (N. Virginia) — la más cercana a México
5. Clic **"Create new project"** — espera ~2 minutos

---

## Paso 2 — Crear las tablas

En el menú izquierdo de Supabase, ve a **SQL Editor** y ejecuta este código:

```sql
-- Tabla de productos
create table products (
  id uuid primary key default gen_random_uuid(),
  user_id text not null,
  item_id text not null,
  data jsonb not null,
  created_at timestamptz default now()
);

-- Tabla de cotizaciones
create table quotes (
  id uuid primary key default gen_random_uuid(),
  user_id text not null,
  item_id text not null,
  data jsonb not null,
  created_at timestamptz default now()
);

-- Tabla de clientes
create table clients (
  id uuid primary key default gen_random_uuid(),
  user_id text not null,
  item_id text not null,
  data jsonb not null,
  created_at timestamptz default now()
);

-- Tabla de configuración
create table settings_company (
  id uuid primary key default gen_random_uuid(),
  user_id text not null,
  item_id text not null,
  data jsonb not null,
  created_at timestamptz default now()
);

create table settings_app (
  id uuid primary key default gen_random_uuid(),
  user_id text not null,
  item_id text not null,
  data jsonb not null,
  created_at timestamptz default now()
);

-- Permisos (RLS - Row Level Security)
alter table products enable row level security;
alter table quotes enable row level security;
alter table clients enable row level security;
alter table settings_company enable row level security;
alter table settings_app enable row level security;

-- Políticas: cada usuario solo ve sus datos
create policy "own data" on products for all using (true);
create policy "own data" on quotes for all using (true);
create policy "own data" on clients for all using (true);
create policy "own data" on settings_company for all using (true);
create policy "own data" on settings_app for all using (true);
```

Clic **"Run"** ✅

---

## Paso 3 — Activar login con Google

1. En Supabase → **Authentication → Providers**
2. Busca **Google** → actívalo
3. Necesitas crear credenciales en Google Cloud:
   - Ve a **[console.cloud.google.com](https://console.cloud.google.com)**
   - Crea un proyecto → **APIs & Services → Credentials**
   - **Create Credentials → OAuth Client ID**
   - Application type: **Web application**
   - Authorized redirect URIs: agrega `https://XXXXXXXX.supabase.co/auth/v1/callback`
     (reemplaza XXXXXXXX con tu proyecto de Supabase)
   - Copia el **Client ID** y **Client Secret**
4. Pégalos en Supabase → Google provider → Guardar ✅

---

## Paso 4 — Obtener tus credenciales

En Supabase → **Settings → API**:
- Copia **Project URL** → es tu `VITE_SUPABASE_URL`
- Copia **anon public key** → es tu `VITE_SUPABASE_ANON_KEY`

---

## Paso 5 — Configurar en Vercel

En tu proyecto de Vercel → **Settings → Environment Variables**:

| Variable | Valor |
|----------|-------|
| `VITE_SUPABASE_URL` | `https://XXXXXXXX.supabase.co` |
| `VITE_SUPABASE_ANON_KEY` | `eyJ...` (tu anon key) |

Después de agregar las variables → **Deployments → Redeploy** ✅

---

## Paso 6 — Agregar tu dominio en Supabase

Si usas un dominio personalizado (ej. `cotizador.eneryuc.mx`), agrégalo en:
Supabase → **Authentication → URL Configuration → Site URL**

---

## ¿Cómo funciona?

- **Sin sesión iniciada:** los datos se guardan solo en tu navegador (localStorage)
- **Con sesión Google:** los datos se sincronizan en la nube automáticamente
- **Desde otro dispositivo:** inicia sesión con el mismo Google y tus datos aparecen
- **Sin internet:** la app sigue funcionando con los datos en caché local
