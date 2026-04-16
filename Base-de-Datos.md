### 3. `Base-de-Datos.md` (Contiene Schema y Roles)

# Base de Datos y Schema

Mascotiq utiliza **Neon PostgreSQL** con el soporte de **Drizzle ORM** para una gestión de datos rápida y tipada.

## Tablas Principales

### 1. `users`
Almacena la identidad sincronizada desde Clerk y el `stripeCustomerId`.
- **Roles:** `user`, `staff`, `admin`.

### 2. `pets`
Información biográfica de las mascotas. El campo `lifeStage` es calculado por el motor.

### 3. `plans` & `products`
- Los **Planes** definen el cobro recurrente en Stripe.
- Los **Productos** son los suplementos asociados a dichos planes a través de `planProducts`.

### 4. `subscriptions` & `orders`
- `subscriptions`: Vincula un usuario, una mascota y un plan de Stripe.
- `orders`: Generadas automáticamente cada mes tras un pago exitoso.

## Gestión de Roles

El sistema maneja permisos granulares:
- **Admin:** Control total (Finanzas, Catálogo, Usuarios).
- **Staff:** Acceso exclusivo a [Flujo de Pedidos](Flujo-de-Pedidos) para logística.
- **User:** Gestión de sus mascotas y suscripciones.

---
[Ver Variables de Entorno →](Variables-de-Entorno)