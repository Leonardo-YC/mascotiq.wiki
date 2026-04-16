## Configuración

Clerk gestiona el registro, login (incluyendo Google OAuth), sesiones y roles de usuario dentro de Mascotiq.

## Webhook de Clerk

El endpoint `/api/webhooks/clerk` escucha el evento `user.created` y crea el registro correspondiente en la tabla `users` de Neon, sincronizando el `id` único de Clerk con el `email` y `name`.

## Metadata de Roles

El rol del usuario se almacena en el objeto `publicMetadata.role` de Clerk y se lee directamente en el middleware para proteger las rutas sin consultar constantemente a la base de datos:

```typescript
const userRole = (authObject.sessionClaims?.metadata as { role?: string })?.role;
```

[Volver a Flujos de Integración →](./flujos-de-integracion.md)

¡Ahora sí tienes el juego de archivos Markdown al 100% para tu Wiki! 🚀🐾