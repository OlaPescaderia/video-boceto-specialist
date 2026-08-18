# Técnica de bloques (prompts de maqueta)

Estructura fija, en inglés, para cada plano generado en Higgsfield:

`[Shot type] · [Subject] · [Tension] · [One visible action] · [Look] · [Camera] · [Light] · [Restrictions] · [Duration]`

## Ejemplo

`Medium close-up · Female dancer mid-turn · Held breath before the drop · She whips her
head toward camera · Warm amber backlight, dust in the air · Slow dolly-in, 35mm ·
Golden hour, single hard source from left · No text overlays, no visible logos · 3s`

## Notas de uso

- Un bloque = un plano. No mezclar varias acciones en el mismo bloque.
- "Tension" ayuda al modelo a mantener intención dramática, no es literal.
- Para continuidad de personaje/coreografía, referenciar siempre stills previos
  aprobados como input además del prompt de texto.
- Si el plano es para motion control (animar una imagen fija con el movimiento de un
  video de referencia), aclararlo explícitamente en las restricciones.
