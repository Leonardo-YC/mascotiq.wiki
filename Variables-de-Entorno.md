# Variables de Entorno

Todas las variables van en `.env.local` en la raíz del proyecto. Este archivo **nunca debe subirse al repositorio**.

## Base de Datos

| Variable | Descripción | Ejemplo |
|---|---|---|
| `DATABASE_URL` | URL de conexión a Neon PostgreSQL | `postgresql://user:pass@host/db?sslmode=require` |

## Clerk (Autenticación)

| Variable | Descripción |
|---|---|
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Clave pública de Clerk (visible en el cliente) |
| `CLERK_SECRET_KEY` | Clave secreta de Clerk (solo en servidor) |
| `CLERK_WEBHOOK_SECRET` | Secreto para verificar webhooks de Clerk |

Obtén estas claves en el dashboard de Clerk → API Keys.

## Stripe (Pagos)

| Variable | Descripción |
|---|---|
| `STRIPE_SECRET_KEY` | Clave secreta de Stripe (sk_test_... en desarrollo) |
| `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` | Clave pública de Stripe |
| `STRIPE_WEBHOOK_SECRET` | Secreto para verificar webhooks de Stripe (whsec_...) |

⚠️ Usa siempre claves `sk_test_` y `pk_test_` en desarrollo. Solo en producción uses las claves live.

## UploadThing (Imágenes)

| Variable | Descripción |
|---|---|
| `UPLOADTHING_SECRET` | Clave secreta de UploadThing |
| `UPLOADTHING_APP_ID` | ID de tu app en UploadThing |

## Google Gemini (IA)

| Variable | Descripción |
|---|---|
| `GEMINI_API_KEY` | API Key de Google AI Studio |

## Nodemailer (Gmail)

| Variable | Descripción |
|---|---|
| `GMAIL_USER` | Tu dirección de Gmail (p.ej. `hola@gmail.com`) |
| `GMAIL_APP_PASSWORD` | Contraseña de aplicación generada en Google (no tu contraseña normal) |

## General

| Variable | Descripción | Ejemplo |
|---|---|---|
| `NEXT_PUBLIC_APP_URL` | URL base del proyecto | `http://localhost:3000` |
| `CRON_SECRET` | Secreto para proteger el endpoint de cron | Cualquier string aleatorio |

## Archivo `.env.local` Completo

```env
# Base de Datos
DATABASE_URL=postgresql://...

# Clerk
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
CLERK_WEBHOOK_SECRET=whsec_...

# Stripe
STRIPE_SECRET_KEY=sk_test_...
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...

# UploadThing
UPLOADTHING_SECRET=sk_live_...
UPLOADTHING_APP_ID=...

# Google Gemini
GEMINI_API_KEY=...

# Nodemailer
GMAIL_USER=tu-correo@gmail.com
GMAIL_APP_PASSWORD=xxxx xxxx xxxx xxxx

# General
NEXT_PUBLIC_APP_URL=http://localhost:3000
CRON_SECRET=mi-secreto-super-seguro