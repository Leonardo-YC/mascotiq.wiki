Mascotiq utiliza **Nodemailer** combinado con el servidor SMTP de Gmail para garantizar la entrega de correos críticos de la plataforma. Las plantillas están construidas utilizando **React Email**, lo que permite diseñarlas con Tailwind CSS y renderizarlas a HTML compatible con la mayoría de clientes de correo.

## Tipos de Correo

| Email | Cuándo se envía | Plantilla |
|---|---|---|
| **Bienvenida** | Al completar el checkout exitosamente | `WelcomeEmail.tsx` |
| **Pago fallido** | Al fallar un cobro de renovación en Stripe | `PaymentFailedEmail.tsx` |
| **Contacto** | Al enviar el formulario de la página de contacto | HTML generado dinámicamente |

Para configurar este servicio localmente, se requieren las variables `GMAIL_USER` y `GMAIL_APP_PASSWORD` detalladas en la sección de [Variables de Entorno](Variables-de-Entorno).