# Mascotiq — Wiki

Bienvenido a la documentación completa de **Mascotiq**, plataforma de suscripción nutricional personalizada para mascotas senior.

---

## ¿Qué es Mascotiq?

Mascotiq es una aplicación web SaaS que determina la **etapa biológica real** de cada mascota (cachorro, adulto o senior) y le asigna automáticamente un plan nutricional mensual con suplementos especializados. El cliente se suscribe una sola vez y recibe su caja cada mes.

El proyecto fue diseñado y desarrollado íntegramente por **Leonardo Yupán Crúz** como proyecto personal full-stack, integrando tecnologías de producción reales: autenticación, pagos recurrentes, IA generativa, almacenamiento de imágenes y correos transaccionales.

---

## Páginas de esta Wiki

### 🏗️ Arquitectura y Configuración
- [[Arquitectura del Proyecto](https://claude.ai/chat/Arquitectura)](Arquitectura)
- [[Stack Tecnológico](https://claude.ai/chat/Stack-Tecnologico)](Stack-Tecnologico)
- [[Instalación Local](https://claude.ai/chat/Instalacion-Local)](Instalacion-Local)
- [[Variables de Entorno](https://claude.ai/chat/Variables-de-Entorno)](Variables-de-Entorno)
- [[Base de Datos y Schema](https://claude.ai/chat/Base-de-Datos)](Base-de-Datos)
- [[Roles y Permisos](https://claude.ai/chat/Roles-y-Permisos)](Roles-y-Permisos)

### 🔄 Flujos y Lógica de Negocio
- [[Motor de Senioridad Biológica](https://claude.ai/chat/Motor-de-Senioridad)](Motor-de-Senioridad)
- [[Flujo del Quiz](https://claude.ai/chat/Flujo-del-Quiz)](Flujo-del-Quiz)
- [[Flujo de Suscripción](https://claude.ai/chat/Flujo-de-Suscripcion)](Flujo-de-Suscripcion)
- [[Flujo de Pedidos](https://claude.ai/chat/Flujo-de-Pedidos)](Flujo-de-Pedidos)
- [[Catálogo y Precios](https://claude.ai/chat/Catalogo-y-Precios)](Catalogo-y-Precios)

### 🔌 Integraciones
- [[Stripe — Pagos y Webhooks](https://claude.ai/chat/Stripe-Integracion)](Stripe-Integracion)
- [[Clerk — Autenticación](https://claude.ai/chat/Clerk-Integracion)](Clerk-Integracion)
- [[Gemini AI — Asistente Nutricional](https://claude.ai/chat/Gemini-IA)](Gemini-IA)
- [[Nodemailer — Emails Transaccionales](https://claude.ai/chat/Emails-Transaccionales)](Emails-Transaccionales)
- [[UploadThing — Subida de Imágenes](https://claude.ai/chat/UploadThing)](UploadThing)

### 🖥️ Páginas de la Aplicación
- [[Páginas Públicas](https://claude.ai/chat/Paginas-Publicas)](Paginas-Publicas)
- [[Dashboard del Cliente](https://claude.ai/chat/Dashboard-Cliente)](Dashboard-Cliente)
- [[Panel de Administración](https://claude.ai/chat/Panel-Admin)](Panel-Admin)

### 🚀 Deploy
- [[Deploy en Vercel](https://claude.ai/chat/Deploy-Vercel)](Deploy-Vercel)
- [[Webhooks en Producción](https://claude.ai/chat/Webhooks-Produccion)](Webhooks-Produccion)

---

## Inicio Rápido

```bash
git clone https://github.com/Leonardo-YC/mascotiq.git
cd mascotiq
npm install
# Configura .env.local con tus credenciales
npx drizzle-kit push
npm run dev
# Visita http://localhost:3000/api/seed para sembrar el catálogo
```

---

## Autor

**Leonardo Yupán Crúz** — Desarrollador Full-Stack, estudiante de Ingeniería de Software en USMP (egreso 2027).

- GitHub: [[@Leonardo-YC](https://github.com/Leonardo-YC)](https://github.com/Leonardo-YC)
- LinkedIn: [[Leonardo Yupán Crúz](https://www.linkedin.com/in/leonardo-yup%C3%A1n-cr%C3%BAz-4b7158336/)](https://www.linkedin.com/in/leonardo-yupán-crúz-4b7158336/)

---

> © 2026 Leonardo Yupán Crúz. Uso personal y educativo únicamente. Ver [[LICENSE](https://claude.ai/blob/main/LICENSE)](../blob/main/LICENSE).