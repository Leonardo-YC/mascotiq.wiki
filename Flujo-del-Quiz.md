# Flujo del Quiz

## Descripción

El quiz es el punto de entrada principal al producto de Mascotiq. Guía al usuario a través de 3 pasos para registrar su mascota y recibir la recomendación de plan. **Requiere login** (el middleware protege `/quiz`).

## Pasos del Quiz

```text
Paso 1: Especie          Paso 2: Datos           Paso 3: Salud
┌─────────────┐         ┌─────────────────┐     ┌──────────────────┐
│  🐕  🐈     │         │ Nombre          │     │ Estómago sensible│
│             │  →      │ Edad (años)     │  →  │ Piel y pelaje    │
│  Perro      │         │ Peso (kg)       │     │ Estrés/ansiedad  │
│  Gato       │         │ Raza (opcional) │     │ (selección       │
│             │         │ ¿Es híbrida?    │     │  múltiple)       │
└─────────────┘         └─────────────────┘     └──────────────────┘
                                                         ↓
                                              processQuizSubmission()
                                                         ↓
                                          • Calcula fecha de nacimiento
                                          • Ejecuta seniority-engine
                                          • Guarda mascota en BD
                                          • Ejecuta recommendation-engine
                                          • Retorna el plan recomendado
```

## Resultado del Quiz

### Si la mascota es senior

- Se muestra el plan recomendado (nombre exacto)
- Botón **"Ver mi plan y suscribirme"** → redirige a `/planes?recommended=Plan+Senior+...`
- En `/planes`, el plan recomendado aparece resaltado y con scroll automático

### Si la mascota NO es senior

- Mensaje informativo con la etapa actual
- Formulario para registrar email y recibir notificación cuando llegue a senior
- Link al Catálogo preventivo

## Server Action: `processQuizSubmission`

```typescript
// src/actions/quiz-actions.ts
export async function processQuizSubmission(
  data: QuizFormData,
  photoUrl?: string
): Promise<QuizSubmissionResult>
```

Este action:

1. Obtiene el `userId` del usuario autenticado via Clerk
2. Calcula la fecha de nacimiento estimada a partir de `ageYears`
3. Llama a `calculateSeniority()` para determinar la etapa (Motor de Senioridad)
4. Inserta la mascota en la tabla `pets`
5. Llama a `generateRecommendationPlan()` para obtener el plan
6. Busca en BD el `stripePriceId` del plan exacto
7. Retorna el resultado con `exactPlanName` y `stripePriceId`