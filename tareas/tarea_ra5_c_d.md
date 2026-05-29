# Práctica RA5 · c+d — Big Data e IA

## 1) Caso
- **Sistema:** Sistema de prevención y detección automatizada de fraude con tarjetas de crédito.
- **Contexto:** Entidad bancaria internacional que procesa millones de transacciones financieras simultáneas a través de datáfonos, cajeros automáticos y pasarelas de pago e-commerce.

## 2) Conceptos
- **Big Data:** Es el conjunto de tecnologías, infraestructuras y metodologías diseñadas para capturar, almacenar y procesar volúmenes masivos de datos que, debido a su tamaño, velocidad de llegada o variedad, no pueden ser gestionados de forma eficiente por bases de datos relacionales tradicionales.
- **Análisis de datos:** Es el proceso técnico de examinar, limpiar, transformar y modelar datos históricos con el objetivo de descubrir patrones, anomalías, correlaciones y tendencias estadísticas ocultas que aporten valor interpretativo al negocio.
- **Machine Learning:** Subcampo de la IA que consiste en el desarrollo de algoritmos que permiten a las computadoras aprender y mejorar de forma autónoma a partir de la experiencia (datos) sin necesidad de ser programadas de manera explícita con reglas fijas.
- **Deep Learning:** Una evolución avanzada del Machine Learning basada en Redes Neuronales Artificiales profundas con múltiples capas ocultas. Está especialmente diseñado para procesar datos complejos y no estructurados (imágenes, voz, texto masivo) extrayendo características de alto nivel por sí mismo.
- **IA:** Es el concepto macro y multidisciplinar que engloba a todas las tecnologías y sistemas capaces de imitar funciones cognitivas humanas, tales como el razonamiento, el aprendizaje, la resolución de problemas y la toma de decisiones autónomas en entornos dinámicos.

## 3) Relación
Los conceptos se estructuran de manera jerárquica y secuencial. El **Big Data** actúa como la base de la pirámide, suministrando la infraestructura y la materia prima (los datos brutos masivos). El **Análisis de datos** interviene a continuación para ordenar, describir y encontrar sentido inicial a esa masa de datos. 

Sobre estos datos estructurados, los algoritmos de **Machine Learning y Deep Learning** actúan como motores matemáticos que entrenan modelos para predecir comportamientos futuros. Finalmente, la **Inteligencia Artificial** engloba toda la solución, utilizando las predicciones de los modelos para razonar en tiempo real y ejecutar una acción autónoma (la decisión).

## 4) Pipeline
1. **Datos masivos:** Captura en tiempo real de millones de transacciones mundiales (importe, ubicación, ID de comercio, hora).
2. **Procesamiento:** Ingesta de los datos mediante herramientas distribuidas (como Apache Spark) para normalizar y limpiar los registros en milisegundos.
3. **Análisis:** Extracción de características estadísticas básicas de la cuenta (ej: saldo disponible, frecuencia media de gasto mensual del cliente).
4. **Modelo ML/DL:** El perfil de la transacción pasa por una red neuronal profunda que calcula un "score" de sospecha matemática.
5. **IA:** El sistema operativo de la IA evalúa el "score" comparándolo con las políticas de seguridad vigentes de la entidad financiera.
6. **Decisión:** El sistema decide de forma autónoma bloquear la tarjeta temporalmente o autorizar el pago de inmediato.

## 5) 5V del Big Data
- **Volumen:** La entidad procesa más de 15.000 transacciones financieras por segundo, lo que equivale a terabytes de nuevos registros que se añaden a los servidores diariamente.
- **Velocidad:** Cada pago individual debe analizarse, puntuarse y aprobarse o rechazarse en un intervalo inferior a 200 milisegundos para no degradar la experiencia de compra del usuario.
- **Variedad:** El sistema maneja datos estructurados (importes, coordenadas GPS, números de cuenta) y datos no estructurados (historial de navegación en la app móvil, firmas digitales, cookies del navegador).
- **Veracidad:** Los datos deben ser totalmente limpios y exactos; un error de formato o un desfase horario en el registro provocaría falsos positivos (bloquear compras legítimas) o falsos negativos (permitir robos).
- **Valor:** Descubrir un patrón de fraude antes de que se propague ahorra millones de euros en indemnizaciones a la entidad bancaria y protege de forma directa la confianza del cliente.

## 6) Ejemplo aplicado
- **Datos:** Ubicación actual del terminal de cobro (ej: París), importe de la operación ($3.500), tipo de comercio (Joyería), dispositivo emisor (tarjeta física) y hora de ejecución (03:15 AM).
- **Análisis:** El sistema calcula que el usuario legítimo vive en Sevilla, que su compra máxima histórica registrada era de $150 y que realizó una consulta de saldo en España hace tan solo 20 minutos.
- **Modelo:** Se aplica un modelo de Deep Learning de detección de anomalías (Autoencoders) que compara los datos de la transacción actual con el comportamiento habitual del usuario y con patrones de fraude conocidos a nivel mundial. El modelo dictamina un 99.4% de probabilidad de fraude.
- **Decisión:** La IA deniega la transacción en el datáfono de París instantáneamente, congela la tarjeta de crédito por seguridad y envía un mensaje SMS con un código de verificación al teléfono móvil real del cliente en Sevilla.

## 7) Tabla
| Concepto | Función |
| :--- | :--- |
| **Big Data** | Infraestructura encargada de almacenar y procesar el flujo masivo e ininterrumpido de transacciones globales. |
| **Análisis** | Descubrimiento de patrones habituales de gasto y cálculo de métricas financieras históricas por cliente. |
| **ML/DL** | Algoritmo predictivo que calcula la probabilidad exacta de que una transacción entrante sea un ataque o un robo. |
| **IA** | Orquestador lógico que toma la acción final de autorizar el pago o bloquear la tarjeta en base a la predicción recibida. |

## 8) Diagrama
```mermaid
graph TD
    A[Usuario usa Tarjeta] --> B[Transacción Web / Datáfono]
    B --> C[Big Data: Ingesta masiva en Spark]
    C --> D[Análisis: Extracción de variables de contexto]
    D --> E[ML/DL: Inferencia del modelo de anomalías]
    E --> F[IA: Evaluación de reglas de negocio y score]
    F -->|Fraude Detectado| G[Decisión: Bloqueo de Tarjeta + Alerta SMS]
    F -->|Operación Segura| H[Decisión: Autorización del Pago]
9) Problemas y soluciones
Problema 1 (Falsos Positivos por Cambio de Comportamiento): Durante periodos festivos o vacaciones (como el Black Friday o viajes internacionales), los patrones de consumo de los usuarios legítimos cambian drásticamente (compras caras, ubicaciones inusuales). Si el modelo es demasiado rígido, bloqueará miles de cuentas legítimas legítimas provocando caos en atención al cliente.

Solución 1 (Modelos adaptativos basados en aprendizaje en línea): Implementar perfiles de usuario dinámicos que recalculen las desviaciones estándar en periodos de alta volatilidad comercial, combinando la inferencia del modelo con geolocalización en segundo plano consentida a través de la App bancaria (DAW/DAM).

Problema 2 (Desequilibrio extremo de clases / Data Bias): En el sector bancario, el fraude representa menos del 0.1% del total de las transacciones. Al entrenar los modelos de Machine Learning, el algoritmo sufre un sesgo severo hacia la clase mayoritaria (transacciones normales) y tiende a ignorar el fraude porque apenas tiene ejemplos para aprender.

Solución 2 (Técnicas de remuestreo sintético y funciones de pérdida ponderadas): Aplicar algoritmos de sobremuestreo como SMOTE (Synthetic Minority Over-sampling Technique) durante el pipeline de preparación de datos para generar ejemplos artificiales pero matemáticamente coherentes de transacciones fraudulentas, equilibrando el dataset antes de entrenar la red neuronal.

10) Fuente
Enlace: Documentación técnica oficial y guías de arquitectura de IBM sobre soluciones de analítica avanzada e Inteligencia Artificial aplicadas a la mitigación y detección de fraude financiero (IBM Counter Fraud Management): https://www.ibm.com/es-es/solutions/fraud-prevention