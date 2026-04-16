# Instalación Local

## Requisitos Previos

Antes de comenzar, asegúrate de tener:

- **Node.js 20+** — [Descargar](https://nodejs.org)
- **Git** — [Descargar](https://git-scm.com)
- Cuenta en **Neon** (PostgreSQL serverless) — [neon.tech](https://neon.tech)
- Cuenta en **Clerk** — [clerk.com](https://clerk.com)
- Cuenta en **Stripe** con modo test activado — [stripe.com](https://stripe.com)
- Cuenta en **UploadThing** — [uploadthing.com](https://uploadthing.com)
- API Key de **Google Gemini** — [aistudio.google.com](https://aistudio.google.com)
- Contraseña de aplicación de **Gmail** para Nodemailer

## Pasos de Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/Leonardo-YC/mascotiq.git
cd mascotiq
```

### 2. Instalar dependencias

```bash
npm install
```

### 3. Crear el archivo de variables de entorno

```bash
cp .env.example .env.local
```

Edita `.env.local` con tus credenciales. Ver la página **Variables de Entorno** para el detalle completo.

### 4. Configurar la base de datos

Aplica el schema a tu instancia de Neon:

```bash
npx drizzle-kit push
```

### 5. Iniciar el servidor de desarrollo

```bash
npm run dev
```

### 6. Sembrar el catálogo inicial

Con el servidor corriendo, visita en tu navegador:
http://localhost:3000/api/seed

Esto creará 8 categorías, 12 productos, 5 planes y sus relaciones.

### 7. Configurar webhooks locales *(opcional, para pruebas de Stripe)*

Instala el CLI de Stripe:

```bash
stripe listen --forward-to localhost:3000/api/webhooks/stripe
```

Copia el webhook secret que aparece y añádelo a `STRIPE_WEBHOOK_SECRET` en `.env.local`.

## Scripts Disponibles

| Script | Descripción |
|---|---|
| `npm run dev` | Servidor de desarrollo con hot reload |
| `npm run build` | Build de producción |
| `npm run start` | Servidor de producción |
| `npm run lint` | Linter ESLint |
| `npx drizzle-kit push` | Aplicar schema a la BD |
| `npx drizzle-kit studio` | UI visual de Drizzle para explorar la BD |