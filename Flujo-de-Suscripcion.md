# Flujo de Suscripción

## Diagrama Completo

```text
Usuario en /planes
       ↓
Selecciona plan + mascota → handleSubscribe()
       ↓
Verificación biológica (¿es senior? ¿plan correcto?)
       ↓
createCheckoutSession(petId, stripePriceId)  [Server Action]
       ↓
Stripe Checkout (hosted page)
       ↓
Stripe redirige a /dashboard?success=true&session_id=xxx
       ↓
dashboard/page.tsx intenta leer la sub de la BD
       ├── Si el webhook ya procesó → muestra plan activo ✅
       └── Si el webhook aún no llegó → fallback: consulta Stripe API
                                          ├── Crea sub en BD directamente
                                          └── Muestra banner "plan activando..."
```

## Server Action: `createCheckoutSession`

```typescript
// src/actions/checkout-action.ts
export async function createCheckoutSession(
  petId: number,
  stripePriceId: string
): Promise<never>
```

Crea una sesión de Stripe Checkout con:

- `metadata: { userId, petId }` — necesario para el webhook
- `customer` o `customer_email` — para vincular con el cliente en Stripe
- `success_url` con `session_id` — para el fallback del dashboard
- `cancel_url` → `/planes`

## Webhook: `checkout.session.completed`

Cuando Stripe confirma el pago exitoso:

1. Guarda el `stripeCustomerId` en `users`
2. Busca el plan en BD por `stripePriceId`
3. Crea la suscripción en `subscriptions`
4. Crea el primer pedido en `orders` con estado `Pendiente`
5. Envía el email de bienvenida vía Nodemailer

## Gestión de la Suscripción

El cliente puede gestionar su suscripción (cancelar, pausar, cambiar método de pago) desde el **Portal de Stripe**, accesible desde el botón **"Gestionar Suscripción"** en el dashboard.

```typescript
// src/actions/customer-portal-action.ts
// IMPORTANTE: el redirect() debe estar FUERA del try/catch
export async function openCustomerPortal(): Promise<never> {
  const url = await stripe.billingPortal.sessions.create({...});
  redirect(url.url);  // ← fuera del try/catch para evitar capturar NEXT_REDIRECT
}
```