# Webhooks en Producción

El paso a producción requiere reconfigurar los enlaces de comunicación automática (Webhooks) entre los servicios de terceros y Vercel. Si este paso se omite, los usuarios no se registrarán en la base de datos y los pagos no generarán suscripciones.

## Stripe

1. Accede al Dashboard de Stripe en modo Live.
2. Ve a Developers → Webhooks → Add Endpoint.
3. URL del endpoint: `https://tu-dominio.com/api/webhooks/stripe`.
4. Selecciona los eventos necesarios (ver [Integración Stripe](Stripe-Integracion)).
5. Copia el nuevo "Signing Secret" (`whsec_...`) y actualiza la variable `STRIPE_WEBHOOK_SECRET` en Vercel.

## Clerk

1. Accede al Dashboard de Clerk y cambia a la instancia de Producción.
2. Ve a Webhooks → Add Endpoint.
3. URL del endpoint: `https://tu-dominio.com/api/webhooks/clerk`.
4. Suscríbete al evento `user.created`.
5. Copia el nuevo "Signing Secret" y actualiza la variable `CLERK_WEBHOOK_SECRET` en Vercel.

**Importante:** Después de cambiar cualquier variable de entorno en Vercel, es necesario realizar un **Redeploy** para que la aplicación absorba las nuevas credenciales.