# Mascotiq — Wiki

Bienvenido a la documentación completa de **Mascotiq**, la plataforma SaaS líder en suscripción nutricional personalizada para mascotas en etapa senior.

---

## ¿Qué es Mascotiq?

Mascotiq es una aplicación web full-stack que determina la **etapa biológica real** de cada mascota basándose en ciencia veterinaria y le asigna automáticamente un plan nutricional mensual con suplementos especializados.

El proyecto fue diseñado y desarrollado íntegramente por **Leonardo Yupán Crúz** como una solución profesional que integra pagos recurrentes, inteligencia artificial generativa y una arquitectura escalable.

---

## Índice de Documentación

### 🏗️ Arquitectura y Configuración

Consulte la [Arquitectura del Proyecto](Arquitectura) para entender la estructura de archivos y el [Stack Tecnológico](Stack-Tecnologico) para conocer las herramientas utilizadas. Para comenzar a trabajar, revise la [Instalación Local](Instalacion-Local) y las [Variables de Entorno](Variables-de-Entorno).

### 🔄 Lógica de Negocio

El corazón del sistema es el [Motor de Senioridad Biológica](Motor-de-Senioridad). El flujo de usuario comienza en el [Quiz](Flujo-del-Quiz), continúa con la [Suscripción](Flujo-de-Suscripcion) y culmina con la gestión de [Pedidos](Flujo-de-Pedidos).

### 🔌 Integraciones de Terceros

Mascotiq utiliza [Stripe](Stripe-Integracion) para finanzas, [Clerk](Clerk-Integracion) para identidad, [Gemini AI](Gemini-IA) para asistencia inteligente, [Nodemailer](Emails-Transaccionales) para comunicación y [UploadThing](UploadThing) para multimedia.

---

## Inicio Rápido

```bash
git clone https://github.com/Leonardo-YC/mascotiq.git
cd mascotiq
npm install
# Configura tus variables en .env.local
npx drizzle-kit push
npm run dev
```

---

## Autor

**Leonardo Yupán Crúz** — Desarrollador Full-Stack & Estudiante de Ingeniería de Software (USMP).

- GitHub: [@Leonardo-YC](https://github.com/Leonardo-YC)
- LinkedIn: [Leonardo Yupán Crúz](https://linkedin.com)

© 2026 Leonardo Yupán Crúz. Uso educativo y profesional. Ver LICENSE.

---

# Arquitectura del Proyecto

## Estructura de Directorios

Mascotiq sigue una estructura modular basada en **Next.js App Router**:

```text
src/
├── app/                 # Rutas, Layouts y APIs
│   ├── (public)/        # Vistas de marketing y ventas
│   ├── (dashboard)/     # Panel del cliente (Auth requerida)
│   ├── (admin)/         # Panel interno (Rol Admin/Staff)
│   └── api/             # Endpoints y Webhooks
├── actions/             # Server Actions (Lógica de servidor)
├── components/          # Componentes UI (Admin, Quiz, Shared)
├── core/                # Motores de cálculo y lógica pura
├── emails/              # Plantillas de React Email
├── lib/                 # Clientes de BD y SDKs (Stripe, Drizzle)
└── middleware.ts        # Protección de rutas y roles
```

## Flujo de Datos

El sistema utiliza **Server Actions** para manejar mutaciones de datos, lo que elimina la necesidad de crear APIs REST tradicionales para la mayoría de las operaciones:

1. **Captura:** El usuario interactúa con un Client Component.
2. **Acción:** Se dispara una Server Action (ej. `processQuizSubmission`).
3. **Persistencia:** La acción valida con Zod y guarda en Neon PostgreSQL vía Drizzle ORM.
4. **Respuesta:** El servidor devuelve el resultado y Next.js revalida la UI.

[Ir a Stack Tecnológico →](Stack-Tecnologico)

---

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