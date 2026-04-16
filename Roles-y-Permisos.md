# Roles y Permisos

## Los Tres Roles

### `user` (Cliente)
El rol por defecto para cualquier persona que se registre. Puede:
- Ver todas las páginas públicas
- Hacer el quiz y registrar mascotas
- Suscribirse a planes
- Gestionar su dashboard (mascotas, suscripciones, pedidos propios)
- Acceder al portal de Stripe para gestionar su pago

### `staff` (Logística)
Asignado manualmente por un admin. Tiene acceso al panel de administración pero solo ve la sección de **Pedidos**. Puede:
- Ver todos los pedidos
- Actualizar el estado de los pedidos (Pendiente → En preparación → Enviado → Entregado)
- Añadir número de guía de envío

### `admin` (Administrador)
Acceso completo al sistema. Puede:
- Todo lo que puede el cliente y el staff
- Ver métricas del negocio (MRR, suscripciones activas, distribución por plan)
- Gestionar el catálogo de productos (crear, editar, eliminar, asignar planes)
- Configurar precios de los planes y sincronizar con Stripe
- Gestionar usuarios (cambiar roles, invitar, eliminar)

## Cómo Asignar un Rol

El rol se gestiona en dos lugares simultáneamente:
1. **Base de datos** — campo `role` en la tabla `users`
2. **Clerk** — campo `publicMetadata.role` del usuario en Clerk

La función `updateUserRole()` en `user-actions.ts` actualiza ambos automáticamente:

```typescript
await db.update(users).set({ role }).where(eq(users.id, userId));
const clerk = await clerkClient();
await clerk.users.updateUser(userId, { publicMetadata: { role } });
```

## Middleware de Protección

`src/middleware.ts` intercepta todas las rutas protegidas:
/quiz        → requiere login
/dashboard   → requiere login
/admin       → requiere login + rol admin o staff

Si un usuario logueado intenta acceder a `/admin` sin tener el rol correcto, es redirigido a `/dashboard`.

## Invitar Nuevos Usuarios

Los administradores pueden invitar usuarios directamente desde el Panel Admin. La invitación se envía vía Clerk con el rol pre-asignado en los `publicMetadata`. El invitado recibe un email para crear su cuenta y, al registrarse, ya tiene el rol asignado.