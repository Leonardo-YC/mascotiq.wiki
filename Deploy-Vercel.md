Mascotiq está optimizado para desplegarse sin fricción en la plataforma serverless de Vercel.

## Pasos para el Primer Deploy

1. **Conecta el repositorio:** Inicia sesión en [vercel.com/new](https://vercel.com/new) e importa tu repositorio de GitHub.
2. **Variables de entorno:** Copia exactamente todas las llaves de tu archivo `.env.local` en la sección de "Environment Variables" de Vercel.
3. **Ajuste de URL:** Modifica la variable `NEXT_PUBLIC_APP_URL` para que coincida con tu dominio de producción asignado (p.ej. `https://mascotiq.vercel.app`).
4. **Desplegar:** Vercel detectará automáticamente que es un proyecto Next.js y ejecutará el build.

## Tareas Post-Deploy

Una vez que el proyecto esté en línea, debes preparar la infraestructura:

1. **Base de datos:** Ejecuta `npx drizzle-kit push` en tu terminal local, asegurándote de que `DATABASE_URL` apunte a la base de datos de producción en Neon.
2. **Sembrar catálogo:** Visita tu dominio seguido de la ruta de seeding (ej. `https://tu-dominio.com/api/seed`).
3. **CORS en Clerk:** Ingresa al Dashboard de Clerk → "Domains" y añade la URL de Vercel para permitir la autenticación cruzada.

## Cron Job (Limpieza Automática)

Vercel maneja la ejecución periódica de rutinas (como limpieza de datos temporales). La configuración reside en el archivo `vercel.json` en la raíz del proyecto:

```json
{
  "crons": [
    {
      "path": "/api/cron",
      "schedule": "0 3 * * *"
    }
  ]
}
```

El endpoint se protege exigiendo el header HTTP `Authorization: Bearer CRON_SECRET`.