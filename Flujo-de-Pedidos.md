# Flujo de Pedidos

## Ciclo de Vida de un Pedido

```text
Stripe cobra el mes → Webhook invoice.paid
                          ↓
              Se crea una nueva Order en BD
              con status = "Pendiente"
                          ↓
              Staff ve el pedido en /admin/pedidos
                          ↓
              Staff cambia a "En preparación"
                          ↓
              Staff empaca y envía → "Enviado" + número de guía
                          ↓
              Staff confirma entrega → "Entregado"
```

## Estados de Pedido

| Estado | Descripción | Quién lo cambia |
|---|---|---|
| Pendiente | Cobro procesado, aún no preparado | Sistema (webhook) |
| En preparación | Staff está preparando la caja | Staff / Admin |
| Enviado | Caja en camino (con número de guía) | Staff / Admin |
| Entregado | Cliente confirmó recepción | Staff / Admin |

## Creación Automática

Los pedidos se crean automáticamente mediante dos webhooks:

- `checkout.session.completed` — crea el primer pedido al suscribirse
- `invoice.paid` — crea un nuevo pedido cada mes de renovación (excepto el `billing_reason = subscription_create` para evitar duplicados)

## Vista del Cliente

En el dashboard, el cliente puede ver el estado actual de su caja del mes y el historial de entregas anteriores. No puede cambiar el estado manualmente — eso solo lo hace el staff o los administradores desde el **Panel de Administración**.