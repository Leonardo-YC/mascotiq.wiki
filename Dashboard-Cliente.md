El área personal del usuario (`/dashboard`) es accesible únicamente tras iniciar sesión vía Clerk.

## Secciones Principales

### Tus Planes Activos
- Visualización de tarjetas compactas con el nombre del plan, precio y fecha de próximo cobro.
- Indicador del estado logístico de la caja del mes (Pendiente, En preparación, Enviado, Entregado).
- Lista detallada de los suplementos incluidos en el plan actual.
- Historial de entregas de meses anteriores.
- Botón directo para "Gestionar Suscripción" que abre el Portal de Stripe.

### Tus Mascotas
- Cuadrícula de tarjetas con la foto, nombre, especie, peso, edad y etapa biológica calculada.
- Opciones para editar información: nombre, peso, edad, raza y fotografía.
- Opción de eliminar mascota (restringido si la mascota tiene una suscripción activa).
- Acceso rápido para añadir nuevas mascotas (redirige al [Flujo del Quiz](Flujo-del-Quiz)).

Ambas secciones cuentan con **paginación interna** optimizada (2 planes o 6 mascotas por página) para mantener un diseño limpio.