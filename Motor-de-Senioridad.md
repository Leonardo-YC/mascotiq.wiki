# Motor de Senioridad Biológica

Este es el algoritmo central desarrollado por **Leonardo Yupán Crúz** para diferenciar a Mascotiq de un e-commerce tradicional.

## Lógica del Algoritmo

A diferencia de la creencia popular de "1 año humano = 7 perrunos", el motor aplica reglas basadas en el desgaste metabólico según el peso:

| Especie | Peso | Edad para ser Senior |
| :--- | :--- | :--- |
| **Gato** | Cualquiera | 7 años |
| **Perro** | < 10 kg (Pequeño) | 9 años |
| **Perro** | 10 - 25 kg (Mediano) | 7 años |
| **Perro** | 25 - 45 kg (Grande) | 6 años |
| **Perro** | > 45 kg (Gigante) | 5 años |

## Implementación
El código reside en `src/core/engines/seniority-engine.ts`. Si la mascota cumple con los criterios, el [Flujo del Quiz](Flujo-del-Quiz) recomienda uno de los 5 planes específicos.