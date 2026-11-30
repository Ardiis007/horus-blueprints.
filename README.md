# Planos (blueprints) de Home Assistant de HORUS

Planos para los controladores HORUS NEXXO 800
(Home Assistant 2026.8.2 o más nuevo).

Guía completa: **HORUS-GUIA-008** (Planos para la grabación de cámaras).

## Grabación de cámara por evento

Hay cuatro planos. Por cada cámara se elige una de dos formas:

- **Día y Noche:** dos automatizaciones con el mismo sensor, la misma
  cámara y el mismo horario.
- **Siempre:** una sola automatización que graba a cualquier hora.

El borrado se crea una sola vez por controlador.

| Plano | Cuándo actúa | Qué hace |
| --- | --- | --- |
| `horus_grabacion_dia.yaml` (Scena - Grabación Cámara - Día) | Se abre la puerta y el horario de oficina está **activo** | Graba 15 s (con 5 s de antes). Sin correo |
| `horus_grabacion_noche.yaml` (Scena - Grabación Cámara - Noche) | Se abre la puerta y el horario de oficina está **inactivo** | Graba 15 s (con 5 s de antes) y después envía el correo de alerta |
| `horus_grabacion_siempre.yaml` (Scena - Grabación Cámara - Siempre) | Se abre la puerta, a cualquier hora | Graba 15 s (con 5 s de antes). Sin horario y sin correo |
| `horus_limpieza_videos.yaml` (Scena - Borrado de Videos) | Todos los días a la hora elegida (07:15) | Borra los `CAM_*.mp4` de más de 3 días en `/media/grabaciones` |

### Requisitos

- Integración SMTP con un destinatario (guía 007, Pasos 1 a 3). Solo para Noche.
- Cámara genérica con reloj de pared y precarga (Pasos 6 a 8).
- Un ayudante **Programación** con el horario de oficina (solo para Día y Noche).
- Comando `shell_command.limpiar_videos_antiguos` en
  `configuration.yaml` (Pasos 9 y 10). Sin él, el borrado falla,
  pero la grabación y el correo funcionan.

### Instalar

En Home Assistant: **Ajustes > Automatizaciones y escenas > Planos >
Importar plano**. Pega la dirección de cada archivo (una por vez),
haz clic en **Vista previa** y en **Importar plano**.

Para actualizar: en **Planos**, menú de tres puntos del plano,
**Volver a importar el plano**.

### Versiones

| Versión | Fecha | Cambio |
| --- | --- | --- |
| 1.0 | 2026-11-25 | Primera versión: planos de día, de noche y de borrado. |
| 1.1 | 2026-11-25 | Nombres estándar: `Scena - Grabación Cámara - Día`, `Scena - Grabación Cámara - Noche` y `Scena - Borrado de Videos`. |
| 1.2 | 2026-11-30 | Nuevo plano `Scena - Grabación Cámara - Siempre`. La guía pasa a ser la HORUS-GUIA-008. |
