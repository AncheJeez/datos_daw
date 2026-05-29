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

## 4) Diferencia
- **Dato:** Es la unidad mínima de información, un elemento primario, bruto y descontextualizado (un número, una fecha, una cadena de texto). Por sí solo no tiene significado ni permite tomar ninguna decisión (ej: saber que alguien reprodujo "180" segundos no nos dice nada).
- **Información:** Es el resultado de procesar, agregar, estructurar y contextualizar esos datos brutos. La información aporta significado, reduce la incertidumbre y revela patrones útiles para el negocio o el desarrollo técnico (ej: descubrir que miles de usuarios abandonan un video en los primeros 180 segundos nos dice que la introducción o el tráiler no son efectivos).

## 5) Ciclo del dato
- **Captura:** Eventos asíncronos en el frontend (JavaScript/React) capturan cada clic, pausa, reproducción y cambio de volumen del usuario utilizando `EventListener`. Estos microeventos se envían mediante peticiones HTTP POST a una API REST del backend.
- **Almacenamiento:** Los datos brutos entran velozmente a una base de datos NoSQL orientada a documentos (como MongoDB) o un almacén de series temporales (como InfluxDB) debido al alto volumen de escrituras por segundo.
- **Procesamiento:** Un proceso Batch nocturno (o un motor de streaming como Apache Kafka/Spark) lee los datos en bruto de la base de datos, los limpia, los unifica por sesión de usuario y calcula agregaciones (medias, sumas, porcentajes).
- **Análisis:** El equipo de analítica de datos o un algoritmo ejecuta consultas SQL/NoSQL avanzadas sobre los datos procesados para generar paneles visuales (Dashboards en Grafana o PowerBI) que muestran el comportamiento del catálogo y el rendimiento de los servidores.
- **Uso:** El equipo de desarrollo utiliza los análisis de rendimiento para optimizar el backend, y el equipo de marketing decide qué nuevas series producir o comprar basándose en el porcentaje de retención de los usuarios.
- **Eliminación o archivo:** Tras 6 meses, los datos de clics específicos y marcas de tiempo detalladas pierden valor operativo. Se exportan a un almacenamiento en frío comprimido y de bajo coste (como AWS S3 Glacier) para auditorías históricas y se borran de la base de datos de producción para liberar espacio y reducir costes de infraestructura.

## 6) Aplicación
- **Decisiones:** 1. *A nivel de infraestructura (DevOps):* Escalar automáticamente el número de servidores en la nube (AWS/Azure) todos los días a las 20:30h para prevenir la saturación durante las horas pico de consumo.
  2. *A nivel de producto (Frontend):* Modificar la interfaz web para ocultar o cambiar la carátula de las películas que tengan una tasa de abandono temprano superior al 40%.
- **Valor:** Transformar datos en información evita que la empresa "asuma" o adivine qué quieren sus clientes o cómo rinde su sistema. Permite optimizar costes de servidores (no pagando de más cuando la app está inactiva) y maximizar los ingresos reduciendo la baja de suscriptores (*churn rate*) mediante un servicio estable y un catálogo personalizado. Si solo tuviéramos datos sin procesar, tendríamos terabytes de discos duros llenos de texto ilegible generando costes financieros pero cero utilidad empresarial.

## 7) Tabla
| Dato | Información |
|:---|:---|
| `720p`, `480p`, `1080p` | Historial de las resoluciones de video que ha experimentado un dispositivo durante su sesión de streaming. |
| `22:15:30`, `22:15:45` | Tiempos exactos en los que un usuario pulsó el botón de "adelantar 15 segundos". |
| `USR-98745`, `Action_Movie` | Registro de que un ID de usuario concreto ha guardado un género específico en su lista de favoritos. |

## 8) Diagrama
```mermaid
graph LR
    A[Usuario realiza acción] --> B[App Frontend - Captura evento]
    B --> C[Base de Datos - Almacenamiento bruto]
    C --> D[Microservicio - Procesamiento/Agregación]
    D --> E[Dashboard/IA - Análisis de patrones]
    E --> F[Decisión de Negocio/Infraestructura]
    F --> A
9) Problemas y soluciones
Problema 1: Datos incompletos por pérdida de conexión (Network Drops). Si el usuario pierde la conexión a internet a mitad de una película, el frontend no puede enviar los últimos eventos de reproducción, dejando registros cortados de forma abrupta que alteran las métricas reales.

Solución 1: Almacenamiento local temporal (Local Porcentaje/Offline buffering). Configurar el script del frontend (Service Workers o localStorage) para que guarde localmente los eventos en caso de desconexión y los reenvíe en lote (batch) al backend de forma automática una vez que la conexión se restablezca.

Problema 2: Datos erróneos o "ruido" provocado por scripts automatizados (Bots). Cuentas automatizadas que abren y cierran videos a velocidades inhumanas para inflar de manera fraudulenta las reproducciones de ciertos contenidos, alterando las métricas de analítica real.

Solución 2: Validación en Backend y Limpieza Algorítmica. Implementar un middleware en el backend que valide que el tiempo transcurrido entre peticiones sea físicamente posible para un humano. Complementariamente, en la fase de procesamiento, descartar cualquier sesión cuyo comportamiento atípico supere los umbrales estándar (ej. abrir 50 videos en 10 segundos).

10) Fuente
Enlace: Documentación oficial y buenas prácticas de Microsoft Learn sobre los fundamentos de los datos, el análisis y la diferencia entre procesamiento transaccional y analítico: https://azure.microsoft.com/es-es/products/category/analytics