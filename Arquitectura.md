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

---

[Ir a Stack Tecnológico →](Stack-Tecnologico)