El backoffice de Mascotiq (`/admin`) está estrictamente protegido. Requiere autenticación y rol de `admin` o `staff`.

## Secciones

### Métricas (`/admin`)
- Indicadores Clave (KPIs): Suscripciones activas, Ingresos MRR, Total de Mascotas, Pedidos Pendientes y Churn Rate.
- Gráfico visual de distribución de suscripciones por plan.
- Panel de estado de pedidos con barras de progreso proporcionales.
- Tabla con el registro de las últimas 6 suscripciones en tiempo real.

### Catálogo (`/admin/catalogo`)
- Gestión completa (CRUD) de los suplementos.
- Editor de campos: nombre, descripción, ingredientes, categoría, precios, asignación de planes e imagen.
- Control de visibilidad (Activo/Inactivo).
- **Nota:** La relación entre productos y planes se administra desde aquí.

### Planes (`/admin/planes`)
- Tarjetas de los 5 planes nutricionales base mostrando sus productos asignados.
- Modal de edición exclusivo para el precio y la frecuencia de cobro.
- Sincronización en tiempo real con la API de [Stripe](Stripe-Integracion) al guardar cambios.

### Pedidos (`/admin/pedidos`)
- Centro de logística para cambiar el estado de las cajas.
- Selector inline para transiciones: Pendiente → En preparación → Enviado → Entregado.
- Modal emergente para registrar el número de guía de envío.
- Buscador, filtros de estado y paginación (10 items por vista).

### Usuarios (`/admin/usuarios`)
- Directorio de todos los clientes registrados.
- Buscador cruzado (por nombre, correo o nombre de mascota).
- Control de roles (cambiar a admin, staff o user).
- Envío de invitaciones directas por email (crea la cuenta en Clerk pre-asignando el rol).
- Función de borrado de usuario (solo para administradores).