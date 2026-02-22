# Reporte de Diseño — Plataforma Adaptativa de Suscripciones (Hiberna)

> Fecha: 21 de febrero de 2026
> Versión: 1.0
> Basado en el Lean Canvas definido en `lean_canvas.md`

---

## Executive Summary

La plataforma adaptativa de gestión de suscripciones Hiberna representa una propuesta de valor diferenciada en un mercado donde el 41% de los consumidores reportan fatiga por suscripciones (Capterra, 2023) y donde el gasto promedio mensual es subestimado en un 40% por los propios usuarios (Kearney, 2023). El diseño propuesto se fundamenta en una **arquitectura multi-agente** orquestada bajo un modelo de supervisor centralizado (Guo et al., 2024), un **motor de decisión híbrido** que combina reglas determinísticas con aprendizaje por refuerzo (Lin et al., 2023), y una estrategia de integración con proveedores basada en alianzas API-first con fallback de automatización robótica de procesos (RPA). El MVP de 8 semanas se centra en la detección de suscripciones vía Open Banking, recomendaciones basadas en reglas, y validación con un segmento de freelancers millennials, alineado con la metodología Lean Startup (Ries, 2011).

---

## Análisis Comparativo de Propuesta de Valor

La siguiente tabla compara la propuesta de valor de Hiberna frente a tres competidores directos utilizando el marco de atributos de valor de Osterwalder et al. (2014). Según Osterwalder y Pigneur (2010), "una propuesta de valor crea valor para un segmento de clientes a través de una mezcla diferenciada de elementos que atienden las necesidades de ese segmento" (p. 22). Este análisis permite identificar las áreas de diferenciación clave donde Hiberna genera ventaja competitiva.

Los competidores seleccionados son:
- **Competidor 1: Rocket Money** (antes Truebill) — adquirida por Rocket Companies por $1.275B en 2021 (TechCrunch, 2021). Plataforma de finanzas personales con cancelación de suscripciones.
- **Competidor 2: Trim** (por OneMain Financial) — servicio de negociación y cancelación de suscripciones basado en IA conversacional.
- **Competidor 3: Bobby** — aplicación de seguimiento manual de suscripciones, reconocida por CNBC Select como "Best free service" (CNBC, 2024).

| Necesidades y atributos / Fuentes de valor | Descripción | Hiberna (Tu PV) | Competidor 1: Rocket Money | Competidor 2: Trim | Competidor 3: Bobby |
|---|---|---|---|---|---|
| **Novedad** | Satisfacer un conjunto completamente nuevo de necesidades que los clientes no percibían anteriormente porque no existía una oferta similar (Osterwalder et al., 2014, p. 24). | **Alta.** Hiberna introduce un concepto inédito: la **gestión adaptativa y conductual** de suscripciones. No solo detecta o cancela, sino que activa y desactiva suscripciones automáticamente basándose en patrones conductuales del usuario — horarios, geolocalización, calendarios — lo que constituye una categoría de producto nueva. Según Tzuo y Weisert (2018), "la economía de suscripciones requiere modelos que evolucionen con el comportamiento del usuario, no contra él" (p. 87). Ningún competidor ofrece optimización conductual dinámica en tiempo real. | **Media.** Fue novedosa al automatizar la cancelación de suscripciones olvidadas cuando se lanzó como Truebill en 2015, pero hoy es un feature integrado en una plataforma financiera más amplia. La adquisición por Rocket Companies la posicionó como herramienta complementaria, no como innovación standalone (Crook, 2021). | **Media-Baja.** Su modelo conversacional vía SMS/Messenger fue innovador en sus inicios, pero el concepto de "asistente que cancela por ti" ya fue replicado por múltiples competidores. Hoy opera principalmente como herramienta de negociación de facturas más que como innovación en suscripciones (Techlicious, 2020). | **Baja.** Bobby es un tracker manual sin componentes de automatización ni inteligencia. Es esencialmente un reemplazo digital de una hoja de cálculo con mejor diseño. No introduce una necesidad nueva; simplifica una existente (MacStories, 2018). |
| **Desempeño** | Mejorar el rendimiento del producto o servicio como forma de crear valor. Sin embargo, la mejora del rendimiento tiene límites cuando no genera crecimiento correspondiente en demanda (Osterwalder et al., 2014, p. 24). | **Alto.** Hiberna mejora el rendimiento de la gestión de suscripciones cualitativamente: no solo encuentra suscripciones, sino que optimiza cuáles deben estar activas en cada momento mediante IA predictiva. El motor de decisión combina señales conductuales para generar un "ahorro inteligente" que aumenta con el tiempo a medida que el modelo aprende. Como señala el Zuora Subscription Economy Index (2024), las empresas con modelos flexibles de monetización crecen 3.4x más rápido que el S&P 500, validando que el rendimiento adaptativo es un diferenciador real. | **Alto.** Identifica eficientemente suscripciones mediante análisis transaccional, negocia facturas automáticamente, y ofrece dashboards de gasto consolidado. El rendimiento como plataforma financiera integral es sólido, con métricas como ahorro promedio reportado de $740/año por usuario (Rocket Money, 2024). | **Medio.** Su rendimiento depende de la comunicación asíncrona (SMS/email) para ejecutar cancelaciones, lo cual introduce latencia. La precisión en detección transaccional es alta, pero la velocidad de ejecución y el alcance de servicios cubiertos es inferior a Rocket Money (Canceli, 2024). | **Bajo.** El rendimiento está limitado por ser completamente manual. El usuario debe ingresar cada suscripción, actualizar precios manualmente, y no hay detección automática. No mejora la eficiencia; solo organiza la información existente (Hulry, 2023). |
| **Personalización** | Adaptar productos y servicios a las necesidades específicas de clientes individuales o segmentos, aprovechando la personalización masiva y la co-creación (Osterwalder et al., 2014, p. 24). | **Muy Alta.** La personalización es el núcleo de Hiberna. El sistema de IA aprende patrones individuales de cada usuario — cuándo trabaja, cuándo consume entretenimiento, cuándo viaja — y adapta las recomendaciones dinámicamente. McKinsey (2021) encontró que la personalización efectiva puede aumentar la satisfacción del cliente en un 20% y la lealtad en un 30%. Hiberna implementa personalización conductual, no solo demográfica: el mismo usuario recibe recomendaciones diferentes un lunes laboral que un sábado de vacaciones. | **Media.** Ofrece alertas personalizables y categorización de gastos, pero la personalización es reactiva (basada en transacciones pasadas) y no conductual. No adapta recomendaciones según contexto temporal o situacional del usuario. | **Baja.** La interacción es genérica: "¿quiere cancelar X?" sin contexto personal. No utiliza patrones de uso para personalizar recomendaciones. El servicio es transaccional, no adaptativo. | **Media-Baja.** Permite personalización visual (colores, iconos, orden), pero no personaliza recomendaciones ni se adapta al comportamiento del usuario. Es personalización estética, no funcional. |
| **Hacer la Tarea** | Crear valor ayudando al cliente a realizar ciertos trabajos que de otro modo tendría que hacer por sí mismo — permitiéndole enfocarse en lo que realmente importa (Osterwalder et al., 2014, p. 25). | **Muy Alta.** Hiberna elimina completamente la tarea de gestionar suscripciones. El usuario no debe monitorear, comparar, cancelar ni reactivar servicios; el sistema lo hace automáticamente. Esto está alineado con el framework de "Jobs to be Done" (Christensen et al., 2016): el trabajo que el cliente necesita hacer no es "cancelar Netflix", sino "no desperdiciar dinero sin sacrificar entretenimiento". Hiberna aborda el job completo, no solo un sub-paso. | **Alta.** Cancela suscripciones con un clic, negocia facturas telefónicas y de cable, y monitorea gastos automáticamente. Hace una parte significativa del trabajo, pero requiere que el usuario decida qué cancelar — la decisión sigue siendo manual (Ramsey Solutions, 2024). | **Media.** Cancela suscripciones por el usuario (contactando al proveedor directamente), pero requiere que el usuario identifique qué quiere cancelar y complete formularios con datos de la cuenta. El proceso no es completamente autónomo (Trim FAQ, 2024). | **Baja.** No ejecuta ninguna tarea por el usuario. Es puramente informativa: muestra cuánto gasta y cuándo se cobran las suscripciones. Toda la acción (cancelar, pausar, cambiar plan) debe realizarla el usuario por su cuenta. |
| **Diseño** | Un producto puede sobresalir por un diseño superior. En moda y electrónica de consumo, el diseño puede ser especialmente relevante para la propuesta de valor (Osterwalder et al., 2014, p. 25). | **Medio-Alto.** Hiberna prioriza una UX minimalista con un dashboard adaptativo que muestra solo la información relevante al contexto del usuario (ej: en horario laboral, resalta suscripciones de productividad). El diseño se enfoca en reducir la carga cognitiva, principio respaldado por la investigación en diseño de interfaces adaptativas. La interfaz debe comunicar "control sin esfuerzo". | **Alto.** Rocket Money invierte significativamente en diseño. Su interfaz es pulida, con gráficos claros de gasto, categorización visual, y una experiencia mobile-first bien ejecutada. Es parte integral de su estrategia como producto de consumo masivo (Wall Street Survivor, 2024). | **Medio-Bajo.** Trim originalmente operaba vía SMS y Messenger, sin interfaz gráfica propia. Aunque ahora tiene un portal web, el diseño es funcional pero no distintivo. La experiencia está centrada en formularios y comunicación textual. | **Alto.** Bobby es reconocida específicamente por su diseño. La interfaz es colorida, minimalista y visualmente atractiva, con iconos personalizables y una estética que destaca frente a apps financieras típicas. Es su principal diferenciador (MacStories, 2018). |
| **Marca / Estatus** | Los clientes encuentran valor en usar y mostrar una marca específica, ya sea que represente lujo, pertenencia, o identidad (Osterwalder et al., 2014, p. 25). | **Medio (potencial alto).** "Hiberna" como marca evoca inteligencia, optimización y control — conceptos aspiracionales para el segmento millennial profesional. El posicionamiento como "tu copiloto financiero inteligente para suscripciones" tiene potencial de generar estatus en la comunidad de early adopters tech-savvy. Al ser una startup nueva, la marca aún no tiene reconocimiento, pero el naming es memorable y diferenciado. | **Alto.** Al ser parte del ecosistema Rocket (Rocket Mortgage, Rocket Homes), tiene respaldo institucional y confianza de marca de una empresa cotizada en NYSE. La adquisición por $1.275B validó su posición en el mercado (Rocket Companies, 2021). | **Medio-Bajo.** Trim perdió identidad de marca al ser adquirida por OneMain Financial. La asociación con una compañía de préstamos personales puede generar disonancia para usuarios que buscan optimización financiera, no crédito. | **Medio.** Bobby tiene reconocimiento en la comunidad Apple/iOS como app indie bien diseñada. Genera cierto estatus entre usuarios que aprecian herramientas independientes y minimalistas, pero su alcance de marca es limitado fuera del ecosistema Apple. |
| **Precio** | Ofrecer valor similar a precio inferior. Las propuestas de bajo precio tienen implicaciones importantes para el resto del modelo de negocio (Osterwalder et al., 2014, p. 25). | **Competitivo con modelo diferenciado.** Hiberna propone un modelo de suscripción base + créditos flexibles. El usuario paga un fee mensual que incluye la gestión inteligente, y los créditos se aplican al consumo real de servicios. El valor percibido es alto porque el ahorro generado supera el costo de la plataforma — el usuario percibe un ROI neto positivo. Según Zuora (2024), el 47% de los usuarios que cancelan servicios lo hacen por aumentos de precio; Hiberna mitiga esto optimizando el gasto total. | **Freemium con premium $6–$12/mes.** Ofrece versión gratuita limitada y premium mensual. El modelo es accesible, pero el costo premium puede percibirse como "otra suscripción más" para gestionar suscripciones — una ironía que el 44% de usuarios fatigados por suscripciones nota (Capterra, 2023). | **Gratuito (con limitaciones).** Trim no cobra por el servicio básico de detección de suscripciones, pero cobra un porcentaje de los ahorros logrados en negociación de facturas. El modelo "gratis" es atractivo, pero el costo oculto en negociación puede reducir la transparencia de precio (Trim FAQ, 2024). | **$1.99 compra única (versión completa).** Es el modelo más económico del mercado. La compra única elimina la ironía de "suscribirse para gestionar suscripciones". Sin embargo, limita la capacidad de la empresa para invertir en desarrollo continuo de features (App Store, 2024). |
| **Reducción de Costos** | Ayudar a los clientes a reducir costos. Un mecanismo importante para crear valor, especialmente cuando libera al cliente de gastos recurrentes y administrativos (Osterwalder et al., 2014, p. 26). | **Muy Alta (diferenciador core).** Reducir costos es la propuesta central de Hiberna. El sistema identifica y elimina gasto desperdiciado en suscripciones mediante: (a) desactivación temporal durante períodos de no-uso, (b) recomendación de downgrades basados en uso real, (c) detección de solapamiento entre servicios. El Lean Canvas de Hiberna define como métrica clave el "ahorro promedio generado por usuario". Según Kearney (2023), los consumidores subestiman su gasto en suscripciones en un 40%; Hiberna ataca directamente esta brecha de percepción. | **Alta.** Rocket Money reporta ahorros promedio de $740/año por usuario mediante cancelación de suscripciones olvidadas y negociación de facturas. La reducción de costos es medible y directa, lo que genera una propuesta de valor clara y cuantificable (The Motley Fool, 2024). | **Media-Alta.** Trim se especializa en negociar precios más bajos con proveedores (cable, internet, seguros). La reducción es tangible, pero solo aplica a servicios negociables — las suscripciones digitales (Netflix, Spotify) no son negociables en precio, lo que limita el alcance (The Ways to Wealth, 2023). | **Baja (indirecta).** Bobby puede ayudar a reducir costos solo en la medida en que el usuario visualice su gasto total y decida actuar manualmente. No ejecuta ninguna acción de ahorro por sí misma. La reducción depende 100% de la disciplina del usuario. |
| **Reducción de Riesgos** | Los clientes valoran reducir los riesgos asociados a comprar productos o servicios. Garantías, SLAs, y protecciones mitigan la incertidumbre (Osterwalder et al., 2014, p. 26). | **Media-Alta.** Hiberna reduce el riesgo de: (a) pagar por servicios no utilizados sin saberlo, (b) perder acceso a un servicio necesario al cancelarlo prematuramente (el sistema reactiva automáticamente), (c) cargos sorpresa por renovaciones olvidadas. El modelo de créditos flexibles también reduce el riesgo de compromiso a largo plazo con un solo proveedor. La transparencia en el uso real de cada servicio mitiga la incertidumbre financiera mensual. | **Media-Alta.** Alertas de cargos inusuales, recordatorios de renovación, y monitoreo continuo de transacciones reducen el riesgo de cargos inesperados. La integración bancaria ofrece visibilidad completa, lo que reduce la incertidumbre financiera (The Penny Hoarder, 2024). | **Media.** La cancelación gestionada por un tercero reduce el riesgo de conflicto con proveedores, pero introduce un nuevo riesgo: depender de un intermediario para una acción crítica. Si Trim falla en cancelar, el usuario sigue pagando. | **Baja.** Los recordatorios de fecha de cobro reducen marginalmente el riesgo de cargos olvidados, pero no hay protección activa contra renovaciones automáticas, cargos duplicados, o servicios no utilizados. |
| **Accesibilidad** | Poner productos y servicios a disposición de clientes que antes no tenían acceso, sea mediante innovación del modelo de negocio, nuevas tecnologías, o ambas (Osterwalder et al., 2014, p. 26). | **Alta.** Hiberna democratiza el acceso a servicios premium mediante su modelo de créditos flexibles: un usuario que no puede justificar Netflix + Spotify + HBO por separado puede acceder a estos servicios de forma intermitente según su uso real, pagando solo por lo que consume. Esto es especialmente relevante para el segmento de freelancers y nómadas digitales del Lean Canvas, quienes necesitan acceso flexible a herramientas de productividad y entretenimiento sin compromisos fijos. El modelo de "propiedad fraccionada" de suscripciones es análogo a lo que NetJets hizo con la aviación privada (Osterwalder et al., 2014). | **Media.** Al ofrecer una versión gratuita, Rocket Money hace accesible la gestión financiera a un público amplio. Sin embargo, las features más valiosas (cancelación automatizada, dashboards avanzados) requieren la versión premium, lo que limita la accesibilidad real (Fredeo, 2025). | **Media.** El modelo gratuito de Trim permite acceso sin barreras económicas, pero la dependencia de conectar cuentas bancarias puede ser una barrera de accesibilidad psicológica para usuarios con aversión a compartir datos financieros. | **Alta.** Con un costo de $1.99 (compra única) y una versión gratuita funcional (hasta 5 suscripciones), Bobby tiene la barrera de entrada más baja del mercado. No requiere conexión bancaria ni datos sensibles, lo que la hace accesible incluso a usuarios cautelosos con su privacidad. |
| **Conveniencia / Usabilidad** | Hacer que las cosas sean más convenientes o fáciles de usar puede crear valor sustancial. La facilidad de uso elimina fricciones y genera dominancia de mercado (Osterwalder et al., 2014, p. 26). | **Muy Alta (diferenciador core).** La conveniencia es el segundo pilar de Hiberna junto con la reducción de costos. El sistema opera en piloto automático: el usuario configura sus preferencias una vez y el sistema gestiona todo automáticamente. No necesita abrir la app diariamente, revisar facturas, ni tomar decisiones sobre cada suscripción. Según la encuesta de Deloitte Digital Media Trends (2024), el churn de suscripciones alcanza el 40% en general y el 53% en millennials/Gen Z; la conveniencia de la gestión automatizada ataca directamente esta fricción. La UVP del Lean Canvas — *"Una sola plataforma que optimiza automáticamente tus suscripciones para que solo pagues por lo que realmente usas"* — es esencialmente una promesa de conveniencia máxima. | **Alta.** La experiencia de "cancelar con un clic" es altamente conveniente. La integración bancaria automática elimina la entrada manual de datos. Sin embargo, el usuario aún debe revisar y aprobar cada recomendación, lo cual introduce cierta fricción en el flujo (Ramsey Solutions, 2024). | **Media.** El proceso de cancelación requiere que el usuario complete formularios con datos de su cuenta de cada servicio, y la ejecución es asíncrona (días, no minutos). La conveniencia está limitada por la necesidad de interacción manual en múltiples puntos (Canceli, 2024). | **Media.** La app es fácil de usar e intuitiva, pero la entrada y mantenimiento de datos es completamente manual. Cada nueva suscripción debe ser agregada y cada cambio de precio actualizado por el usuario. La conveniencia se limita a la visualización, no a la acción. |

---

## 1. Arquitectura de Agentes

### 1.1 Diseño del Sistema Multi-Agente

Basándonos en el framework de sistemas multi-agente definido por Wooldridge (2009), un agente es "un sistema computacional situado en algún entorno, que es capaz de acción autónoma en ese entorno para alcanzar sus objetivos de diseño" (p. 15). La plataforma Hiberna requiere múltiples agentes especializados que colaboren de manera orquestada.

Guo et al. (2024) en su survey presentado en IJCAI 2024 identifican tres patrones principales de orquestación para sistemas multi-agente basados en LLM: *centralizado* (supervisor), *descentralizado* (peer-to-peer), y *híbrido*. Para Hiberna, se recomienda un **modelo híbrido de supervisor con pipelines paralelos**, donde:

#### Agentes Propuestos

| Agente | Responsabilidad | Herramientas (Tools) | Modelo de IA |
|---|---|---|---|
| **Agente Orquestador (Supervisor)** | Coordina la ejecución de todos los agentes. Decide qué agentes activar según el contexto. Gestiona prioridades y conflictos entre recomendaciones. | Message bus, state manager, priority queue | LLM (GPT-4o / Claude) para razonamiento complejo |
| **Agente de Monitoreo de Uso** | Recolecta y normaliza señales de uso de cada suscripción del usuario. Genera métricas de consumo. | APIs de proveedores, Open Banking API, scraping controlado | ML clásico (clasificación de patrones de uso) |
| **Agente de Señales Conductuales** | Captura e interpreta señales contextuales: calendario, geolocalización, horario, modo dispositivo. | Google Calendar API, geolocation services, device APIs | Modelo de inferencia bayesiana |
| **Agente de Decisión** | Evalúa señales + métricas de uso para generar recomendaciones de activar/desactivar/downgrade. | Motor de reglas, modelo RL, knowledge base de planes/precios | Híbrido: reglas + RL (ver Sección 3) |
| **Agente de Ejecución** | Ejecuta las acciones aprobadas: activar, pausar, cancelar, cambiar plan en el proveedor. | APIs de proveedores, RPA (Selenium/Playwright), webhooks | Determinístico (no requiere IA) |
| **Agente de Notificación** | Comunica decisiones, recomendaciones y confirmaciones al usuario. Gestiona preferencias de canal. | Push notifications, email, SMS, in-app messaging | LLM para generación de mensajes naturales |
| **Agente de Aprendizaje** | Recopila feedback del usuario (aceptar/rechazar recomendaciones) y ajusta modelos. | Feature store, model registry, A/B testing framework | RL + feedback loop |

#### Comunicación Inter-Agente

Siguiendo el patrón de comunicación event-driven descrito por Bellemare (2020), los agentes se comunican mediante un **message bus asíncrono** (Apache Kafka o Redis Streams). Cada agente publica eventos tipados y los agentes interesados se suscriben:

```
[Señales Conductuales] --evento: "contexto_actualizado"--> [Orquestador]
[Monitoreo de Uso]     --evento: "uso_bajo_detectado"--> [Orquestador]
[Orquestador]          --comando: "evaluar_suscripcion"--> [Decisión]
[Decisión]             --evento: "recomendacion_generada"--> [Notificación]
[Usuario]              --evento: "recomendacion_aprobada"--> [Ejecución]
[Ejecución]            --evento: "accion_completada"--> [Aprendizaje]
```

Newman (2021) enfatiza que "la arquitectura de microservicios permite que cada servicio sea desplegado, escalado y actualizado independientemente" (p. 4), lo cual aplica directamente al modelo multi-agente: cada agente puede escalar según su carga sin afectar al resto.

### 1.2 Modelo de Orquestación

Se propone un **modelo de supervisor centralizado con ejecución paralela**:

1. El **Agente Orquestador** recibe eventos de los agentes de monitoreo y señales.
2. Evalúa si la combinación de eventos justifica activar al Agente de Decisión.
3. El Agente de Decisión puede consultar en paralelo al Agente de Monitoreo (datos históricos) y al Agente de Señales (contexto actual).
4. La recomendación generada pasa al Agente de Notificación.
5. Tras aprobación del usuario, el Agente de Ejecución actúa.
6. El resultado alimenta al Agente de Aprendizaje.

Este modelo evita el caos de la comunicación peer-to-peer pura manteniendo un punto de control central, pero permite la ejecución paralela de tareas independientes para optimizar latencia (Guo et al., 2024).

---

## 2. Señales Conductuales

### 2.1 Fuentes de Datos Viables

La recolección de señales conductuales debe equilibrar **precisión predictiva**, **costo de implementación** y **aceptabilidad de privacidad**. La siguiente tabla prioriza las señales identificadas:

| Señal | Fuente | Precisión | Costo | Privacidad | Prioridad MVP |
|---|---|---|---|---|---|
| **Hora del día / día de la semana** | Reloj del dispositivo | Alta | Muy bajo | Sin riesgo | P0 |
| **Eventos de calendario** | Google Calendar / Outlook API | Alta | Bajo | Medio (requiere OAuth) | P0 |
| **Uso de apps específicas** | Screen Time API (iOS) / Digital Wellbeing (Android) | Muy alta | Medio | Alto (datos sensibles) | P1 |
| **Geolocalización (zona horaria)** | GPS / IP geolocation | Media | Bajo | Alto (dato personal) | P1 |
| **Modo del dispositivo** | Do Not Disturb, Modo Avión, Focus Mode | Media-Alta | Bajo | Bajo | P0 |
| **Transacciones bancarias** | Open Banking API / Plaid | Alta | Alto | Muy alto (dato financiero) | P0 |
| **Patrones de login** | Cookies / API de proveedor | Alta | Medio-Alto | Alto | P2 |
| **Viajes / vacaciones** | Calendario + Geolocalización | Alta | Medio | Alto | P1 |

### 2.2 Estrategia de Priorización

Se aplica una estrategia de **señales de alta precisión y bajo costo primero**:

1. **Nivel 0 (MVP):** Hora del día, calendario, modo dispositivo, transacciones bancarias. Estas señales son suficientes para inferir si un usuario está en "modo trabajo" o "modo ocio" sin requerir datos altamente sensibles.
2. **Nivel 1 (Post-MVP):** Uso de apps, geolocalización, detección de viajes.
3. **Nivel 2 (Escala):** Patrones de login en proveedores, análisis de contenido consumido.

### 2.3 Consideraciones de Privacidad y Consentimiento

Cavoukian (2011) define siete principios fundamentales de Privacy by Design que deben incorporarse desde la arquitectura:

1. **Proactivo, no reactivo:** Incorporar protecciones de privacidad antes del lanzamiento, no como parche posterior.
2. **Privacidad como configuración por defecto:** Todas las señales conductuales deben estar desactivadas inicialmente; el usuario activa explícitamente cada fuente.
3. **Privacidad embebida en el diseño:** El sistema debe procesar señales localmente cuando sea posible (edge computing) y enviar solo inferencias, no datos crudos.

Adicionalmente, el GDPR (Reglamento General de Protección de Datos, 2016/679) establece en su Artículo 25 la obligación de implementar "protección de datos por diseño y por defecto" (Parlamento Europeo y Consejo de la Unión Europea, 2016). Para Hiberna, esto implica:

- **Consentimiento granular:** El usuario debe poder habilitar/deshabilitar cada fuente de señal individualmente.
- **Minimización de datos:** Solo capturar las señales estrictamente necesarias para la recomendación.
- **Derecho al olvido:** Capacidad de eliminar todos los datos conductuales en cualquier momento.
- **Transparencia:** Explicar al usuario por qué se le hace cada recomendación y qué señales la generaron.

---

## 3. Motor de Decisión con IA

### 3.1 Enfoque Híbrido: Reglas + ML + RL

Se recomienda un enfoque por fases que evoluciona en complejidad:

**Fase 1 — Reglas Determinísticas (MVP):**
- Si uso < 20% del tiempo disponible en el último mes → recomendar downgrade.
- Si uso = 0% en los últimos 14 días → recomendar pausa.
- Si el usuario está en horario laboral (según calendario) → desactivar entretenimiento.
- Si hay solapamiento detectado entre dos servicios (ej: Spotify + YouTube Music) → recomendar consolidación.

**Fase 2 — ML Supervisado (Post-MVP):**
- Clasificador entrenado con datos de usuarios (features: patrones de uso, señales conductuales, historial de decisiones).
- Predice probabilidad de que el usuario use cada suscripción en los próximos N días.

**Fase 3 — Reinforcement Learning (Escala):**

Lin et al. (2023) en su survey sobre RL en sistemas de recomendación publicado en *Knowledge-Based Systems* demuestran que "el aprendizaje por refuerzo es especialmente adecuado para manejar la interacción secuencial y dinámica usuario-sistema y para considerar el engagement a largo plazo" (p. 2). Para Hiberna, el agente RL:

- **Estado:** Perfil de uso actual, señales conductuales, historial de recomendaciones.
- **Acción:** Activar, desactivar, recomendar downgrade, recomendar consolidación, no hacer nada.
- **Recompensa:** +1 si el usuario acepta la recomendación, +2 si reporta satisfacción post-acción, -1 si rechaza, -3 si reporta insatisfacción (ej: perdió acceso a algo que necesitaba).

### 3.2 Solución al Problema de Cold Start

El cold start — la incapacidad de hacer recomendaciones precisas sin datos históricos — es uno de los desafíos más estudiados en sistemas de recomendación (Pereira et al., 2023). Para Hiberna:

1. **Onboarding inteligente:** Cuestionario inicial de 5 preguntas que captura: horario típico, suscripciones actuales, presupuesto mensual deseado, tolerancia al riesgo (¿prefiere ahorrar agresivamente o conservadoramente?).
2. **Reglas heurísticas iniciales:** El sistema comienza con reglas universales (no se necesita Netflix a las 9am de un lunes) que son válidas para la mayoría de usuarios del segmento target.
3. **Collaborative filtering:** Usuarios similares (mismo segmento demográfico, mismas suscripciones) sirven como proxy para recomendaciones iniciales.
4. **Exploración controlada:** El sistema realiza recomendaciones conservadoras al inicio (solo sugerencias, nunca acciones automáticas) y va ganando autonomía a medida que acumula feedback.

### 3.3 Flujo de Decisión

```
Señal detectada (ej: "usuario en horario laboral")
    │
    ▼
Agente de Señales → normaliza y publica evento
    │
    ▼
Agente Orquestador → evalúa relevancia → activa Agente de Decisión
    │
    ▼
Agente de Decisión:
    ├── Consulta reglas determinísticas
    ├── Consulta modelo ML (predicción de uso)
    ├── Consulta modelo RL (acción óptima)
    └── Genera recomendación con confidence score
    │
    ▼
Si confidence > 0.8 y usuario autorizó auto-ejecución:
    → Agente de Ejecución actúa directamente
Si confidence < 0.8 o usuario requiere aprobación:
    → Agente de Notificación envía recomendación
    │
    ▼
Feedback del usuario → Agente de Aprendizaje → actualiza modelos
```

---

## 4. Integraciones con Proveedores

### 4.1 Estado de APIs Disponibles

La integración con proveedores de suscripciones es el desafío técnico más significativo de Hiberna. El panorama actual es fragmentado:

| Proveedor | API Disponible | Capacidad de Gestión de Suscripción vía API | Estrategia |
|---|---|---|---|
| **Spotify** | Sí (Web API) | No — la API permite control de playback y playlists, pero no gestión de suscripción (planes, pausas, cancelaciones). Spotify restringió endpoints en noviembre 2024 (Spotify for Developers, 2024). | Alianza directa o RPA |
| **Netflix** | No (cerrada en 2014) | No — Netflix cerró su API pública el 14 de noviembre de 2014, limitándola a "un pequeño número de socios selectos" (Perez, 2014). | Alianza directa obligatoria |
| **Adobe Creative Cloud** | Parcial (Admin API) | Solo para cuentas empresariales via Admin Console API. No disponible para cuentas individuales. | Alianza directa o RPA |
| **YouTube Premium** | No directa | Google no ofrece API para gestionar suscripciones de YouTube Premium. | Alianza directa o RPA |
| **Servicios con Stripe** | Sí (Customer Portal) | Los servicios que usan Stripe Billing pueden ofrecer portales de autoservicio para que los clientes gestionen sus suscripciones. Hiberna podría integrarse como intermediario si el proveedor lo permite (Stripe, 2024). | Integración via Stripe |

### 4.2 Estrategia de Integración por Fases

**Fase 1 — Detección pasiva (MVP):**
- Integración con Open Banking / Plaid para detectar cobros de suscripciones en las transacciones bancarias del usuario.
- No requiere integración directa con ningún proveedor.
- El sistema identifica, categoriza y cuantifica las suscripciones activas.

**Fase 2 — Alianzas estratégicas:**
- Negociar acuerdos con proveedores medianos (no Netflix/Spotify inicialmente) que se beneficien de ofrecer modelos flexibles.
- Proveedores de SaaS de productividad, educación online, y fitness digital son más propensos a alianzas porque tienen mayor churn y se benefician de la retención (Tzuo & Weisert, 2018).
- Modelo de negocio para el proveedor: Hiberna reduce churn al pausar suscripciones (en lugar de cancelarlas permanentemente), generando retención a largo plazo.

**Fase 3 — RPA como fallback:**
- Para proveedores sin API y sin alianza, implementar automatización robótica de procesos (RPA) usando herramientas como Playwright o Selenium para ejecutar acciones en los portales web de los proveedores.
- `[SUPUESTO]` Esta estrategia tiene riesgos legales significativos (ver Sección de Riesgos).

### 4.3 Riesgos Técnicos y Legales

- **Términos de servicio:** La mayoría de proveedores prohíben el acceso automatizado a sus plataformas. El uso de RPA podría violar ToS y resultar en suspensión de cuentas de usuarios.
- **Fragilidad del scraping:** Los portales web cambian frecuentemente, rompiendo las integraciones RPA. El costo de mantenimiento es alto.
- **Responsabilidad legal:** Si Hiberna cancela una suscripción y el usuario pierde acceso a datos o contenido, la responsabilidad legal podría recaer en Hiberna.
- **Regulación financiera:** Si Hiberna gestiona pagos o créditos, podría necesitar licencias de intermediario financiero dependiendo de la jurisdicción.

---

## 5. MVP Técnico

### 5.1 Stack Tecnológico Recomendado

Aplicando el principio de MVP de Ries (2011) — "el producto mínimo viable es la versión de un nuevo producto que permite a un equipo recolectar la máxima cantidad de aprendizaje validado sobre los clientes con el menor esfuerzo" (p. 77) — el stack propuesto optimiza velocidad de desarrollo sobre escalabilidad prematura:

| Componente | Tecnología | Justificación |
|---|---|---|
| **Frontend** | Next.js 14+ (React) + Tailwind CSS | SSR para SEO, componentes reutilizables, ecosistema maduro |
| **Backend API** | FastAPI (Python) | Tipado, async, ideal para ML/IA, rápido de desarrollar |
| **Base de Datos** | PostgreSQL + Redis (cache) | Relacional para datos de usuario, Redis para estado de sesión |
| **Detección de Suscripciones** | Plaid API / Belvo (LATAM) | Conexión bancaria para detectar cobros recurrentes |
| **Motor de Reglas (v1)** | Python puro (if/else + config YAML) | Suficiente para MVP, sin over-engineering |
| **Notificaciones** | Firebase Cloud Messaging + SendGrid | Push + email con costos mínimos |
| **Autenticación** | Auth0 / Clerk | SSO rápido de implementar, OAuth integrado |
| **Hosting** | Vercel (frontend) + Railway/Fly.io (backend) | Deploy rápido, scaling automático, bajo costo inicial |
| **Monitoreo** | Sentry + PostHog | Errores + analytics de producto |

### 5.2 Flujo de Usuario Mínimo

```
1. REGISTRO → OAuth (Google/Apple)
2. CONECTAR BANCO → Plaid/Belvo vincula cuenta bancaria
3. DETECCIÓN → Sistema analiza transacciones, identifica suscripciones
4. DASHBOARD → Usuario ve todas sus suscripciones, gasto mensual total,
   y "gasto fantasma" (suscripciones con 0 uso detectado)
5. RECOMENDACIONES → Sistema sugiere: "No has usado [X] en 30 días.
   ¿Quieres pausar/cancelar? Ahorrarías $Y/mes."
6. ACCIÓN → Usuario aprueba → Sistema guía cancelación (manual en MVP)
7. RESUMEN MENSUAL → Email con ahorro logrado vs. mes anterior
```

### 5.3 Métrica de Validación Principal

**Ahorro mensual promedio generado por usuario activo (AMPU - Average Monthly Per User savings).**

- **Hipótesis:** Los usuarios del segmento target tienen al menos $30 USD/mes en suscripciones subutilizadas.
- **Meta MVP:** Demostrar un ahorro promedio de ≥$15 USD/mes por usuario activo dentro de las primeras 4 semanas de uso.
- **Métricas secundarias:**
  - Tasa de activación (% de registros que conectan al menos una cuenta bancaria).
  - Tasa de adopción de recomendaciones (% de sugerencias aceptadas).
  - NPS (Net Promoter Score) a las 4 semanas.

---

## Próximos Pasos Recomendados

1. **Semana 1–2:** Validar demanda con landing page + lista de espera. Meta: 500 registros en 2 semanas.
2. **Semana 2–4:** Desarrollar integración con Plaid/Belvo y motor de detección de suscripciones.
3. **Semana 4–6:** Implementar dashboard de suscripciones y motor de reglas v1 para recomendaciones.
4. **Semana 6–7:** Beta cerrada con 50 early adopters (freelancers del segmento target).
5. **Semana 7–8:** Iterar basándose en feedback, medir AMPU, y preparar pitch para ronda pre-seed.
6. **Post-MVP:** Iniciar conversaciones de alianzas con 3–5 proveedores de SaaS/streaming medianos.
7. **Q2 Post-lanzamiento:** Implementar Agente de Señales Conductuales (calendario, horario) y migrar de reglas a ML.
8. **Q3 Post-lanzamiento:** Evaluar viabilidad de modelo RL con datos acumulados de 1,000+ usuarios.

---

## Riesgos y Mitigaciones

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| **Proveedores bloquean integraciones o niegan alianzas** | Alta | Crítico | Comenzar con detección pasiva (Open Banking) que no requiere cooperación de proveedores. Priorizar proveedores medianos con incentivo de retención. |
| **Usuarios no confían en conectar su cuenta bancaria** | Media-Alta | Alto | Ofrecer modo manual como alternativa. Usar proveedores certificados (Plaid) con branding de seguridad. Implementar Privacy by Design desde el día 1 (Cavoukian, 2011). |
| **El ahorro generado no justifica el costo de la plataforma** | Media | Crítico | Validar hipótesis de $15+/mes de ahorro en beta antes de definir pricing. Si el ahorro es menor, pivotar a propuesta de conveniencia sobre ahorro. |
| **Regulación financiera limita operaciones** | Media | Alto | Consultar con abogado fintech antes del lanzamiento. Operar inicialmente solo como "recomendador" sin ejecutar transacciones financieras directamente. |
| **Cold start genera recomendaciones malas que erosionan confianza** | Media | Alto | Comenzar con reglas conservadoras y explícitas. Nunca ejecutar acciones automáticas sin historial suficiente. Solicitar feedback explícito en cada recomendación. |
| **Competidores establecidos (Rocket Money) añaden features similares** | Media | Medio | Diferenciarse en la capa de inteligencia conductual — los competidores actuales son reactivos (detectan), Hiberna es proactiva (predice y actúa). Velocidad de ejecución como ventaja temporal. |
| **Violación de GDPR/privacidad por manejo inadecuado de datos conductuales** | Baja-Media | Muy Alto | Implementar los 7 principios de Privacy by Design (Cavoukian, 2011). Contratar DPO (Data Protection Officer) antes del lanzamiento en mercados europeos. |
| **RPA frágil rompe integraciones frecuentemente** | Alta | Medio | Limitar RPA al mínimo. Priorizar alianzas API-first. Implementar monitoreo robusto de integraciones con alertas automáticas. |

---

## Referencias

Bellemare, A. (2020). *Building event-driven microservices: Leveraging organizational data at scale*. O'Reilly Media. ISBN: 978-1-492-05789-5.

Capterra. (2023). *How businesses can address subscription fatigue*. https://www.capterra.com/resources/subscription-fatigue/

Cavoukian, A. (2011). *Privacy by design: The 7 foundational principles*. Information and Privacy Commissioner of Ontario. https://www.ipc.on.ca/en/media/1826/download?attachment=

Christensen, C. M., Hall, T., Dillon, K., & Duncan, D. S. (2016). Know your customers' "jobs to be done." *Harvard Business Review*, *94*(9), 54–62.

CNBC Select. (2024). *The best subscription trackers of 2026*. https://www.cnbc.com/select/best-subscription-trackers/

Crook, J. (2021, December 20). Rocket Companies buys Truebill for $1.275B. *TechCrunch*. https://techcrunch.com/2021/12/20/rocket-companies-buys-truebill-for-1-275b/

Deloitte. (2024). *Digital media trends survey, 18th edition: Customization and personalization lead the SVOD revolution*. Deloitte Insights. https://www.deloitte.com/us/en/insights/industry/technology/digital-media-trends-consumption-habits-survey/2024/customization-and-personalization-lead-the-svod-revolution.html

Guo, T., Chen, X., Wang, Y., Chang, R., Pei, S., Chawla, N. V., Wiest, O., & Zhang, X. (2024). Large language model based multi-agents: A survey of progress and challenges. In *Proceedings of the Thirty-Third International Joint Conference on Artificial Intelligence (IJCAI-24)* (pp. 8048–8057). https://doi.org/10.24963/ijcai.2024/890

Kearney. (2023). *Subscription economy consumer survey*. A.T. Kearney.

Lin, J., Zhao, K., Zheng, Y., Wang, J., & Gao, J. (2023). Deep reinforcement learning in recommender systems: A survey and new perspectives. *Knowledge-Based Systems*, *264*, Article 110335. https://www.sciencedirect.com/science/article/pii/S0950705123000850

McKinsey & Company. (2021). *The value of getting personalization right—or wrong—is multiplying*. McKinsey & Company. https://www.mckinsey.com/capabilities/growth-marketing-and-sales/our-insights/the-value-of-getting-personalization-right-or-wrong-is-multiplying

Newman, S. (2021). *Building microservices: Designing fine-grained systems* (2nd ed.). O'Reilly Media. ISBN: 978-1-492-03402-5.

Osterwalder, A., & Pigneur, Y. (2010). *Business model generation: A handbook for visionaries, game changers, and challengers*. John Wiley & Sons. ISBN: 978-0-470-87641-1.

Osterwalder, A., Pigneur, Y., Bernarda, G., Smith, A., & Papadakos, T. (2014). *Value proposition design: How to create products and services customers want*. John Wiley & Sons. ISBN: 978-1-118-96805-5.

Parlamento Europeo y Consejo de la Unión Europea. (2016). Reglamento (UE) 2016/679 relativo a la protección de las personas físicas en lo que respecta al tratamiento de datos personales (Reglamento General de Protección de Datos). *Diario Oficial de la Unión Europea*, L 119/1. https://gdpr-info.eu/

Pereira, B., Usman, A., & Rahim, N. (2023). User cold start problem in recommendation systems: A systematic review. *IEEE Access*, *11*, 136552–136567. https://www.researchgate.net/publication/376140792

Perez, S. (2014, June 13). Netflix will shut down public API support for third-party developers on November 14. *TechCrunch*. https://techcrunch.com/2014/06/13/netflix-api-shutdown/

Ries, E. (2011). *The lean startup: How today's entrepreneurs use continuous innovation to create radically successful businesses*. Crown Business. ISBN: 978-0-307-88789-4.

Rocket Companies. (2021, December 20). Rocket Companies to acquire Truebill, adding rapidly expanding financial empowerment FinTech to the Rocket platform [Press release]. https://ir.rocketcompanies.com/news-and-events/press-releases/press-release-details/2021/Rocket-Companies-to-Acquire-Truebill-Adding-Rapidly-Expanding-Financial-Empowerment-FinTech-to-the-Rocket-Platform/default.aspx

Spotify for Developers. (2024, November 27). *Introducing some changes to our Web API*. https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api

Stripe. (2024). *Stripe Billing documentation*. https://stripe.com/docs/billing

Tzuo, T., & Weisert, G. (2018). *Subscribed: Why the subscription model will be your company's future—and what to do about it*. Portfolio/Penguin Random House. ISBN: 978-0-525-53646-8.

Wooldridge, M. (2009). *An introduction to multiagent systems* (2nd ed.). John Wiley & Sons. ISBN: 978-0-470-51946-2.

Zuora. (2024). *Subscription Economy Index: SEI report 2024*. https://www.zuora.com/press-release/sei-report-2024/
