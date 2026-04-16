<div align="center">
  <img src="https://mascotiq.vercel.app/images/logo-email.png" alt="Mascotiq Logo" width="120" />
  
  # Mascotiq: Documentación Técnica y Arquitectura
  
  *Centro de conocimiento para la ingeniería, diseño y operaciones de la plataforma Mascotiq.*
</div>

---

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
git clone [https://github.com/Leonardo-YC/mascotiq.git](https://github.com/Leonardo-YC/mascotiq.git)
cd mascotiq
npm install
# Configura tus variables en .env.local
npx drizzle-kit push
npm run dev
```

---

## Autor

**Leonardo Yupán Crúz** — Desarrollador Full-Stack & Estudiante de Ingeniería de Software.

- GitHub: [@Leonardo-YC](https://github.com/Leonardo-YC)
- LinkedIn: [Leonardo Yupán Crúz](https://linkedin.com)

© 2026 Leonardo Yupán Crúz. Uso educativo y profesional. Ver LICENSE.