# Stripe — Pagos y Webhooks

La integración con Stripe es robusta y maneja el ciclo de vida completo del cliente.

## Componentes de la Integración

1. **Stripe Checkout:** Se utiliza para la suscripción inicial, pasando el `petId` en la metadata.
2. **Customer Portal:** Permite a los clientes de Mascotiq cancelar o pausar su plan sin intervención manual.
3. **Webhooks:** El sistema escucha eventos críticos en `/api/webhooks/stripe`:
   - `invoice.paid`: Crea un nuevo pedido automáticamente.
   - `customer.subscription.deleted`: Refleja la cancelación en la base de datos local.

## Sincronización de Precios
Cuando el Administrador cambia un precio en el [Panel Admin](Panel-Admin), Mascotiq crea un nuevo objeto `Price` en Stripe y actualiza el `stripePriceId` en Neon.

---
[Ver configuración de Clerk →](Clerk-Integracion)