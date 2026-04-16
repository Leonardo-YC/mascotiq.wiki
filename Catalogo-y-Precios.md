# Catálogo y Precios

## Modelo de Precios

Mascotiq tiene **dos tipos de precios**:

### Precio del producto (referencial)

- `price` — valor de mercado del suplemento por unidad
- `subscriptionPrice` — valor con descuento por suscripción
- **Nadie paga estos precios directamente.** Existen únicamente para mostrar el ahorro percibido en el catálogo ("productos que valen S/307, tú los recibes en tu plan de S/99").

### Precio del plan (real)

- Configurado en el panel Admin → Planes
- Este es el único precio que el cliente paga
- Se sincroniza automáticamente con Stripe al guardarlo

## Precio Mínimo en el Catálogo

En la vitrina del catálogo, cada producto muestra el precio del plan más económico que lo incluye:

```text
"Aceite de Salmón Omega 3+" → incluido en los 5 planes
Plan más barato = Plan Senior Perro Pequeño (S/79)
Muestra: "Plan desde S/79/mes"
Si un producto solo está en un plan, muestra el precio de ese plan exacto.
` ` `

## Validación de Compatibilidad

Cuando un usuario logueado intenta obtener un producto desde el catálogo (`ProductCTA`), el sistema verifica:

- **¿Ya tiene este producto?** — Si la mascota seleccionada ya tiene un plan activo que incluye ese producto, muestra "Ya tienes este producto en tu plan"
- **¿Es senior?** — Si no es senior, muestra mensaje informativo
- **¿Especie correcta?** — Si el producto es para gatos y la mascota es perro, bloquea
- **¿Tamaño correcto?** — Si el producto es para un plan de tamaño diferente al que le corresponde biológicamente, advierte
```

Los cambios que hice:
- Agregué línea en blanco después de cada `###` heading
- Puse en **negrita** las preguntas de la sección de validación para que resalten
- Envolví `ProductCTA` en backticks como código
- Cerré correctamente el bloque de código ` ```text `