# Práctica RA5 · a+b — Datos e información

## 1) Caso
- **Sistema:** Plataforma web de contenido en Streaming (Video on Demand).
- **Contexto:** Aplicación web global donde miles de usuarios reproducen contenido multimedia en tiempo real, interactúan con la interfaz (pausa, adelantar, cambiar de idioma) y valoran el catálogo.

## 2) Datos
* `2026-05-29 22:05:12` (Marca de tiempo - Timestamp).
* `USR-98745` (ID de usuario alfanumérico).
* `180` (Segundos de reproducción acumulados).
* `"Pulp Fiction"` (String con el título del contenido).
* `720p` (Resolución de video activa).

## 3) Información
* **Tasa de abandono temprano:** El usuario `USR-98745` ha cerrado la reproducción de `"Pulp Fiction"` tras reproducir solo 180 segundos de un total de 154 minutos, lo que indica una falta de interés inicial o un problema de carga en los primeros minutos.
* **Degradación de la calidad de red:** El sistema detecta que el 35% de los usuarios conectados en la zona geográfica del Aljarafe (Sevilla) han bajado su resolución de 1080p a 720p de forma simultánea a partir de las 22:00h.
* **Horas pico de consumo:** El volumen de peticiones web se triplica de lunes a viernes entre las 21:00h y las 23:30h, concentrando el 60% del tráfico diario de la plataforma.

