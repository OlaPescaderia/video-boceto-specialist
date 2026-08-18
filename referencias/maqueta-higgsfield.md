# Flujo de maqueta en Higgsfield (previz antes del rodaje real)

Objetivo: validar look, encuadres y timing ANTES de convocar equipo y locación real.
La maqueta no tiene que ser perfecta — tiene que resolver dudas de dirección.

## Pasos

1. **Definir referencias**: subir stills de referencia (moodboard, capturas, fotos de
   la locación real si existen) vía `media_upload` / `media_import_url`.
2. **Generar stills por plano**: un prompt por plano siguiendo la técnica de bloques
   (`referencias/tecnica-bloques.md`). Usar `generate_image` o `generate_image_batch`
   si son varios planos independientes.
3. **Animar los planos clave**: para los planos donde el movimiento importa (coreo,
   cámara en movimiento), pasar el still a `generate_video` o usar `motion_control` si
   hay un video de referencia de movimiento.
4. **Revisar continuidad**: chequear que look, vestuario y locación se mantengan
   coherentes entre planos antes de dar la maqueta por aprobada.
5. **Aprobación → boceto final**: una vez que Joaco aprueba la maqueta, esos planos se
   trasladan al `boceto-template.md` como referencia visual por plano, y se agregan los
   datos operativos (equipo, horarios, marcas de piso) que la IA no resuelve.

## Qué NO reemplaza la maqueta

- Coordinación de equipo y horarios (eso va en el boceto/shot list).
- Sync de baile a BPM (se resuelve en post, no en la maqueta).
- Decisiones de vestuario final (Marina define sobre la maqueta, no al revés).
