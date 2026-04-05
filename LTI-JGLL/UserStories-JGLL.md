# User Stories - LTI (Leveraging Talent Intelligence)

---

## Funcion 1: Smart Intake & Job Design

### US-1.1: Generacion asistida de job posting con IA

**Como** Reclutador, **quiero** introducir una descripcion breve del puesto y que la IA genere automaticamente un job posting completo (titulo, responsabilidades, competencias, rango salarial sugerido) **para** reducir el tiempo de creacion de ofertas y asegurar publicaciones de alta calidad sin depender de mi experiencia redactando.

**Story Points:** 8

**Criterios de aceptacion:**

- **Given** el Reclutador esta en la pantalla de creacion de nueva posicion y ha introducido una descripcion breve (minimo 50 caracteres) con el titulo del rol
  **When** pulsa "Generar con IA"
  **Then** el sistema genera en menos de 10 segundos un borrador completo con: titulo optimizado, descripcion de responsabilidades, lista de competencias requeridas y deseables, y rango salarial sugerido basado en datos de mercado.

- **Given** el sistema ha generado un borrador de job posting
  **When** el Reclutador revisa el contenido
  **Then** puede editar cualquier seccion manualmente y regenerar secciones individuales con IA manteniendo las ediciones en las demas secciones.

- **Given** el sistema ha generado un borrador de job posting
  **When** el Reclutador no ha proporcionado informacion sobre ubicacion o tipo de contrato
  **Then** la IA utiliza los datos del departamento y posiciones previas similares como valores por defecto, indicando claramente que son sugerencias editables.

---

### US-1.2: Deteccion automatica de sesgo en el lenguaje del puesto

**Como** Reclutador, **quiero** que el sistema analice automaticamente el lenguaje de la descripcion del puesto y detecte terminos con sesgo de genero, edad u origen **para** garantizar publicaciones inclusivas que atraigan un pool diverso de candidatos.

**Story Points:** 5

**Criterios de aceptacion:**

- **Given** el Reclutador tiene un borrador de job posting (generado por IA o escrito manualmente)
  **When** el sistema realiza el analisis de sesgo automaticamente al guardar o generar
  **Then** muestra un indicador visual de sesgo (score 0-100) junto a cada termino o frase problematica resaltada en el texto, con una explicacion del sesgo detectado.

- **Given** el sistema ha detectado terminos con sesgo en el job posting
  **When** el Reclutador hace clic en un termino resaltado
  **Then** el sistema muestra al menos 2 alternativas inclusivas sugeridas que el Reclutador puede aceptar con un clic o ignorar.

- **Given** el Reclutador ha corregido todos los terminos con sesgo detectados
  **When** el score de sesgo se recalcula
  **Then** el indicador se actualiza en tiempo real reflejando la mejora, y al alcanzar un score >= 90 se muestra un badge de "Lenguaje inclusivo verificado".

---

### US-1.3: Templates inteligentes basados en posiciones previas exitosas

**Como** Reclutador, **quiero** que el sistema me sugiera templates de job posting basados en posiciones similares que se cerraron exitosamente en mi empresa **para** reutilizar estructuras probadas y acelerar la creacion de nuevas ofertas.

**Story Points:** 5

**Criterios de aceptacion:**

- **Given** el Reclutador inicia la creacion de una nueva posicion e introduce el titulo del rol
  **When** existen al menos 3 posiciones cerradas con status "filled" en el mismo departamento o con titulo similar
  **Then** el sistema sugiere hasta 3 templates ordenados por relevancia, mostrando el titulo original, time-to-hire y numero de candidatos que tuvo cada uno.

- **Given** el Reclutador selecciona un template sugerido
  **When** se aplica al nuevo job posting
  **Then** el sistema pre-rellena todos los campos con los datos del template, y resalta en color diferente las secciones que podrian necesitar actualizacion (como rango salarial si han pasado mas de 6 meses).

- **Given** no existen posiciones previas similares suficientes en la empresa
  **When** el Reclutador inicia la creacion de una posicion
  **Then** el sistema ofrece templates genericos del sector (basados en la industria de la empresa) en lugar de no mostrar ninguna sugerencia.

---

## Funcion 2: AI-Powered Sourcing

### US-2.1: Busqueda de candidatos con lenguaje natural

**Como** Reclutador, **quiero** buscar candidatos en la base de datos interna y fuentes externas conectadas utilizando una consulta en lenguaje natural **para** encontrar perfiles relevantes sin necesidad de construir queries booleanas complejas.

**Story Points:** 13

**Criterios de aceptacion:**

- **Given** el Reclutador esta en la pantalla de sourcing y escribe una consulta en lenguaje natural (ej: "desarrollador senior Python con experiencia en fintech y disponible para remoto en Europa")
  **When** ejecuta la busqueda
  **Then** el sistema devuelve candidatos ordenados por relevancia semantica, indicando para cada uno el porcentaje de match y que criterios de la consulta cumple o no cumple.

- **Given** el sistema ha devuelto resultados de busqueda
  **When** el Reclutador aplica filtros adicionales (ubicacion, seniority, disponibilidad)
  **Then** los resultados se refinan en tiempo real sin perder el ranking de relevancia semantica original.

- **Given** el Reclutador realiza una busqueda que incluye fuentes externas (LinkedIn, GitHub, portales)
  **When** las fuentes externas estan conectadas y activas
  **Then** los resultados combinan candidatos internos y externos, diferenciandolos visualmente e indicando la fuente de cada uno.

---

### US-2.2: Scoring automatico semantico de candidatos

**Como** Reclutador, **quiero** que el sistema asigne automaticamente un score de compatibilidad a cada candidato respecto a una posicion abierta basandose en analisis semantico de su CV **para** priorizar a los candidatos mas relevantes sin revisar manualmente cientos de CVs.

**Story Points:** 13

**Criterios de aceptacion:**

- **Given** un candidato ha aplicado a una posicion abierta y su CV esta disponible en el sistema
  **When** el motor de IA procesa la aplicacion
  **Then** genera un score de compatibilidad (0-100) con un desglose por dimensiones: habilidades tecnicas, experiencia relevante, formacion y fit cultural estimado.

- **Given** el scoring de un candidato se ha completado
  **When** el Reclutador consulta el detalle del score
  **Then** puede ver la explicacion de cada dimension (que elementos del CV contribuyeron positiva o negativamente) para entender la valoracion de la IA.

- **Given** el Reclutador considera que un score no refleja correctamente al candidato
  **When** ajusta manualmente el peso de las dimensiones de scoring para esa posicion (ej: priorizar experiencia sobre formacion)
  **Then** el sistema recalcula los scores de todos los candidatos de esa posicion con los nuevos pesos y actualiza el ranking.

---

### US-2.3: Deteccion de candidatos pasivos con alta probabilidad de cambio

**Como** Reclutador, **quiero** que el sistema identifique candidatos pasivos en la base de datos que tengan alta probabilidad de estar abiertos a un cambio laboral **para** contactarlos proactivamente antes que la competencia.

**Story Points:** 8

**Criterios de aceptacion:**

- **Given** existen candidatos en la base de datos que no estan en un proceso activo
  **When** el sistema ejecuta el analisis periodico de probabilidad de cambio (basado en antiguedad en puesto actual, actividad reciente en la plataforma, patrones del mercado)
  **Then** genera una lista de candidatos pasivos ordenada por probabilidad de cambio, con un indicador (alta/media/baja) y los factores que contribuyen a esa estimacion.

- **Given** el Reclutador consulta la lista de candidatos pasivos para una posicion abierta
  **When** selecciona candidatos para contactar
  **Then** puede iniciar un flujo de outreach directamente desde la plataforma, y los candidatos contactados se vinculan automaticamente a la posicion como "sourced".

- **Given** un candidato pasivo identificado por el sistema es contactado y responde
  **When** el candidato muestra interes
  **Then** el sistema crea automaticamente una aplicacion en estado inicial del pipeline de la posicion, preservando el historial de la interaccion de sourcing.

---

## Funcion 3: Screening & Evaluacion Inteligente

### US-3.1: Pre-screening con cuestionarios adaptativos generados por IA

**Como** Reclutador, **quiero** que el sistema genere automaticamente cuestionarios de pre-screening adaptados al perfil del puesto y los envie a los candidatos **para** filtrar de forma objetiva y eficiente antes de invertir tiempo en entrevistas.

**Story Points:** 8

**Criterios de aceptacion:**

- **Given** una posicion abierta tiene un job posting aprobado con requisitos definidos
  **When** el Reclutador activa el pre-screening para esa posicion
  **Then** la IA genera un cuestionario de entre 5 y 15 preguntas adaptadas a las competencias clave del puesto, incluyendo preguntas tecnicas, situacionales y de motivacion, que el Reclutador puede revisar y ajustar antes de enviarlo.

- **Given** un candidato ha recibido el cuestionario de pre-screening
  **When** completa y envia sus respuestas
  **Then** el sistema evalua automaticamente las respuestas, genera un score de pre-screening (0-100) y clasifica al candidato como "apto", "a revisar" o "no apto" segun los umbrales configurados para la posicion.

- **Given** el cuestionario incluye preguntas abiertas
  **When** la IA evalua las respuestas
  **Then** proporciona un resumen del analisis de cada respuesta abierta con los puntos fuertes y debiles detectados, no solo una puntuacion numerica.

---

### US-3.2: Video-entrevistas asincronas con analisis automatico

**Como** Reclutador, **quiero** enviar video-entrevistas asincronas a los candidatos y que el sistema genere un resumen automatico con analisis de sentimiento **para** evaluar mas candidatos en menos tiempo sin sacrificar profundidad en la evaluacion.

**Story Points:** 13

**Criterios de aceptacion:**

- **Given** el Reclutador ha configurado un set de preguntas para video-entrevista asincrona en una posicion
  **When** un candidato en la etapa correspondiente del pipeline recibe la invitacion
  **Then** el candidato accede a una interfaz donde graba sus respuestas pregunta por pregunta, con un tiempo maximo configurable por pregunta, y puede re-grabar antes de enviar.

- **Given** un candidato ha completado y enviado su video-entrevista
  **When** el sistema procesa las grabaciones
  **Then** genera una transcripcion completa, un resumen ejecutivo de las respuestas clave, y un indicador de sentimiento (positivo/neutro/negativo) por cada respuesta, disponibles en menos de 30 minutos tras el envio.

- **Given** el Reclutador o Hiring Manager accede al resumen de una video-entrevista
  **When** revisa el analisis generado
  **Then** puede ver el video original junto al resumen y las marcas de tiempo de los momentos clave identificados por la IA, pudiendo saltar directamente a esos puntos del video.

---

### US-3.3: Scorecards predictivas basadas en patrones historicos

**Como** Hiring Manager, **quiero** que las scorecards de evaluacion incluyan predicciones de exito del candidato basadas en patrones de contrataciones previas **para** tomar decisiones mas informadas y reducir el riesgo de malas contrataciones.

**Story Points:** 8

**Criterios de aceptacion:**

- **Given** un candidato tiene evaluaciones completadas (score IA, pre-screening, scorecards de entrevistadores)
  **When** el Hiring Manager consulta la vista consolidada del candidato
  **Then** el sistema muestra una scorecard predictiva que incluye: probabilidad estimada de exito en el puesto (basada en patrones de contrataciones previas similares), las 3 fortalezas principales y los 3 riesgos principales detectados.

- **Given** la empresa tiene menos de 10 contrataciones previas en posiciones similares
  **When** el sistema genera la scorecard predictiva
  **Then** indica claramente que la prediccion tiene baja confianza por datos historicos insuficientes, y complementa con benchmarks del sector en lugar de solo datos internos.

- **Given** el Hiring Manager consulta la scorecard predictiva
  **When** quiere entender el razonamiento de la IA
  **Then** puede expandir cada prediccion para ver los factores que la IA considero, los candidatos historicos similares que fundamentan la prediccion, y el nivel de confianza de cada factor.

---

## Funcion 4: Colaboracion en Tiempo Real

### US-4.1: Panel unificado reclutador-hiring manager

**Como** Hiring Manager, **quiero** acceder a un panel compartido con el Reclutador donde vea el estado del pipeline de mis posiciones en tiempo real **para** tener visibilidad completa del proceso sin necesidad de pedir actualizaciones por email.

**Story Points:** 8

**Criterios de aceptacion:**

- **Given** el Hiring Manager tiene posiciones abiertas asignadas
  **When** accede a su panel principal
  **Then** ve todas sus posiciones con el numero de candidatos por etapa del pipeline, los ultimos movimientos (candidatos que avanzaron, entrevistas completadas, scorecards pendientes), y alertas relevantes, actualizados en tiempo real sin necesidad de refrescar.

- **Given** el Reclutador mueve un candidato de etapa en el pipeline
  **When** el Hiring Manager tiene el panel abierto
  **Then** el cambio se refleja en menos de 2 segundos en su pantalla, con una animacion visual sutil que indica el movimiento y una notificacion in-app.

- **Given** el Hiring Manager quiere ver el detalle de un candidato especifico
  **When** hace clic en el candidato desde el panel
  **Then** accede a toda la informacion del candidato (CV, scores, evaluaciones, comentarios, historial) filtrada segun sus permisos de rol, sin salir de la plataforma.

---

### US-4.2: Comentarios y evaluaciones en vivo con @mentions

**Como** Hiring Manager, **quiero** dejar comentarios y evaluaciones sobre candidatos directamente en la plataforma, mencionando a otros participantes del proceso **para** centralizar la comunicacion y acelerar las decisiones sin depender de emails dispersos.

**Story Points:** 5

**Criterios de aceptacion:**

- **Given** el Hiring Manager esta viendo el perfil de un candidato
  **When** escribe un comentario y menciona a otro usuario con @nombre
  **Then** el comentario se publica en tiempo real en el hilo del candidato, el usuario mencionado recibe una notificacion instantanea (in-app y email segun sus preferencias), y el comentario queda vinculado a la etapa actual del pipeline.

- **Given** multiples usuarios estan viendo el mismo candidato simultaneamente
  **When** uno de ellos escribe un comentario
  **Then** todos los demas lo ven aparecer en tiempo real sin refrescar, con indicador de quien esta viendo el perfil en ese momento (presencia).

- **Given** el Hiring Manager quiere evaluar rapidamente a un candidato sin escribir un comentario extenso
  **When** utiliza la evaluacion rapida (pulgar arriba/abajo + etiqueta opcional)
  **Then** la evaluacion se registra y es visible para el Reclutador inmediatamente, agregandose a la vista consolidada del candidato junto con las evaluaciones de otros participantes.

---

### US-4.3: Decision Room para deliberacion estructurada

**Como** Reclutador, **quiero** activar un espacio virtual de deliberacion donde el equipo de contratacion vote y argumente sobre los candidatos finalistas de forma estructurada **para** tomar decisiones transparentes, documentadas y basadas en datos.

**Story Points:** 13

**Criterios de aceptacion:**

- **Given** una posicion tiene al menos 2 candidatos en etapa finalista
  **When** el Reclutador crea una Decision Room para esa posicion
  **Then** el sistema genera automaticamente una vista comparativa de los candidatos finalistas con: scores IA, promedios de scorecards, fortalezas/debilidades detectadas, y la recomendacion de la IA, y notifica a todos los participantes autorizados.

- **Given** la Decision Room esta abierta y los participantes acceden
  **When** cada participante emite su voto (aprobar/rechazar/abstenerse) sobre cada candidato
  **Then** debe incluir una argumentacion escrita obligatoria, y los votos se muestran en tiempo real a todos los participantes una vez que todos han votado (para evitar sesgo de anclaje, los votos se ocultan hasta que todos voten).

- **Given** la deliberacion ha concluido y hay un candidato seleccionado
  **When** el Reclutador cierra la Decision Room con la decision final
  **Then** el sistema documenta automaticamente la decision con audit trail completo (votos, argumentos, recomendacion IA, decision final), inicia el flujo de oferta para el candidato seleccionado, y prepara el feedback personalizado para los candidatos no seleccionados.

---

## Funcion 5: Automatizacion de Workflows

### US-5.1: Diseno visual de pipelines con drag & drop

**Como** Reclutador, **quiero** disenar pipelines de contratacion personalizados usando un editor visual drag & drop **para** adaptar el proceso a cada tipo de posicion sin depender de configuraciones tecnicas.

**Story Points:** 13

**Criterios de aceptacion:**

- **Given** el Reclutador accede al editor de workflows
  **When** crea un nuevo pipeline
  **Then** dispone de un canvas visual donde puede arrastrar y soltar etapas predefinidas (screening, phone screen, entrevista tecnica, entrevista cultural, oferta) y etapas custom, conectarlas en secuencia o en paralelo, y reordenarlas libremente.

- **Given** el Reclutador ha configurado un pipeline con etapas
  **When** guarda el workflow
  **Then** el sistema valida que el pipeline tiene al menos una etapa inicial y una etapa final, que no hay etapas huerfanas (sin conexion), y muestra errores de validacion claros si la configuracion es invalida.

- **Given** el Reclutador quiere reutilizar un pipeline existente
  **When** marca un workflow como "plantilla"
  **Then** el workflow queda disponible para ser seleccionado al crear nuevas posiciones, y al aplicarlo se crea una copia independiente que puede ser modificada sin afectar la plantilla original.

---

### US-5.2: Triggers inteligentes y avance automatico de etapa

**Como** Reclutador, **quiero** configurar reglas de avance automatico y triggers en el pipeline (ej: si score IA >= 80, avanzar a siguiente etapa) **para** que el proceso fluya sin intervencion manual en los pasos que pueden automatizarse.

**Story Points:** 8

**Criterios de aceptacion:**

- **Given** el Reclutador esta configurando una etapa del pipeline
  **When** define una regla de avance automatico
  **Then** puede combinar condiciones con operadores logicos (AND/OR): score IA >= umbral, scorecard promedio >= valor, cuestionario completado, tiempo transcurrido, y el sistema muestra una preview de cuantos candidatos actuales cumplirian esa regla.

- **Given** un candidato cumple todas las condiciones de avance automatico de su etapa actual
  **When** el sistema evalua las reglas del trigger
  **Then** el candidato avanza automaticamente a la siguiente etapa, se registra en el audit log que el avance fue automatico (no manual), y se envian las notificaciones configuradas (al candidato, al reclutador y a los participantes de la siguiente etapa).

- **Given** el Reclutador quiere configurar triggers de comunicacion
  **When** asocia una accion automatica a un cambio de etapa (ej: enviar email de confirmacion, enviar prueba tecnica, recordatorio de feedback pendiente en 48h)
  **Then** el sistema ejecuta la accion en el momento configurado y registra el resultado (email enviado, prueba asignada, recordatorio programado) en el historial de la aplicacion.

---

### US-5.3: Scheduling automatico de entrevistas con deteccion de disponibilidad

**Como** Reclutador, **quiero** que el sistema programe automaticamente las entrevistas detectando la disponibilidad cruzada entre candidatos y entrevistadores **para** eliminar el ping-pong de emails para coordinar agendas.

**Story Points:** 8

**Criterios de aceptacion:**

- **Given** un candidato ha avanzado a una etapa que requiere entrevista y los entrevistadores asignados tienen sus calendarios sincronizados (Google Calendar u Outlook)
  **When** el sistema inicia el scheduling automatico
  **Then** identifica los 3 proximos slots disponibles comunes entre el candidato y los entrevistadores (respetando horarios laborales y zonas horarias), y envia al candidato un enlace para elegir su horario preferido.

- **Given** el candidato ha seleccionado un horario de entrevista
  **When** confirma su eleccion
  **Then** el sistema crea el evento en los calendarios de todos los participantes, genera y adjunta el enlace de videoconferencia, y envia confirmaciones por email con los detalles de la entrevista y la informacion del candidato a los entrevistadores.

- **Given** no existe disponibilidad comun en los proximos 5 dias laborales
  **When** el sistema no encuentra slots compatibles
  **Then** notifica al Reclutador indicando el conflicto, muestra que entrevistadores son el cuello de botella, y sugiere alternativas: ampliar el rango de busqueda, sustituir un entrevistador por otro disponible del mismo perfil, u ofrecer horarios fuera del rango habitual.

---

## Backlog Priorizado

### Metodologia de priorizacion

Cada user story se evalua en dos ejes:

- **Valor de negocio** (1-5): impacto en diferenciacion competitiva, reduccion de time-to-hire, adopcion de usuarios y generacion de ingresos.
- **Complejidad tecnica** (1-5): esfuerzo de implementacion considerando integraciones, IA, infraestructura real-time y dependencias.

La **prioridad** se calcula como: `Valor / Complejidad` (ratio mayor = priorizar antes). Ante ratios iguales, se prioriza por valor absoluto mas alto.

### Matriz de evaluacion

| Prioridad | ID | User Story | Valor (1-5) | Complejidad (1-5) | Ratio | SP | Justificacion |
|---|---|---|---|---|---|---|---|
| 1 | US-1.1 | Generacion asistida de job posting con IA | 5 | 3 | 1.67 | 8 | Es la funcionalidad "wow" del producto. Demuestra el valor de la IA nativa desde el primer uso. Baja barrera de adopcion. Tecnicamente viable con LLM (Claude API) sin modelos propios. Imprescindible para el MVP. |
| 2 | US-4.1 | Panel unificado reclutador-hiring manager | 5 | 3 | 1.67 | 8 | Resuelve directamente el pain #2 del Lean Canvas (desconexion recruiter-manager). Es la base de toda la colaboracion. Sin esto, LTI es solo otro ATS. Requiere WebSockets pero es patron conocido. |
| 3 | US-4.2 | Comentarios y evaluaciones en vivo con @mentions | 4 | 2 | 2.00 | 5 | Ratio mas alto, pero depende de US-4.1. Complemento natural del panel unificado. Complejidad baja (CRUD + notificaciones real-time ya existentes del panel). Alto impacto en engagement diario de hiring managers. |
| 4 | US-1.2 | Deteccion automatica de sesgo en lenguaje | 4 | 2 | 2.00 | 5 | Diferenciador competitivo claro (ningun ATS mainstream lo tiene nativo). Complejidad moderada-baja (NLP + diccionario + Claude API). Requisito de compliance cada vez mas demandado. Se integra naturalmente con US-1.1. |
| 5 | US-5.1 | Diseno visual de pipelines drag & drop | 5 | 4 | 1.25 | 13 | Fundamental para la operativa diaria. Sin pipelines configurables, no hay ATS. Alta complejidad de frontend (editor visual) pero valor critico. Habilita US-5.2 y US-5.3. |
| 6 | US-2.2 | Scoring automatico semantico de candidatos | 5 | 4 | 1.25 | 13 | Core de la propuesta de valor (IA nativa en screening). Requiere pipeline de embeddings + modelo de scoring. Alto valor pero necesita infraestructura de IA (SageMaker). Es el motor que alimenta la automatizacion. |
| 7 | US-1.3 | Templates inteligentes de posiciones previas | 3 | 2 | 1.50 | 5 | Mejora incremental sobre US-1.1. Bajo esfuerzo (queries sobre datos existentes + UI de sugerencias). Valor moderado: acelera adopcion pero no es diferenciador. |
| 8 | US-5.2 | Triggers inteligentes y avance automatico | 5 | 3 | 1.67 | 8 | Donde la automatizacion cobra vida real. Depende de US-5.1 (pipeline) y US-2.2 (scores). Complejidad moderada (motor de reglas + event bus). Alto valor en reduccion de time-to-hire. |
| 9 | US-5.3 | Scheduling automatico de entrevistas | 4 | 3 | 1.33 | 8 | Pain point universal de reclutadores. Requiere integracion con Google Calendar y Microsoft Graph API. Valor alto en eficiencia operativa. Complejidad concentrada en APIs externas y manejo de zonas horarias. |
| 10 | US-3.1 | Pre-screening con cuestionarios adaptativos | 4 | 3 | 1.33 | 8 | Valor alto como filtro previo a entrevistas. Generacion de preguntas con LLM es directa (similar a US-1.1). Requiere interfaz candidato + evaluacion automatica de respuestas abiertas. |
| 11 | US-4.3 | Decision Room para deliberacion estructurada | 4 | 4 | 1.00 | 13 | Diferenciador unico en el mercado ATS. Alta complejidad: votacion en tiempo real, comparativas IA, logica de ocultacion de votos, audit trail. Depende de US-4.1, US-4.2 y US-2.2. Alto valor pero para fase posterior. |
| 12 | US-2.1 | Busqueda de candidatos con lenguaje natural | 4 | 5 | 0.80 | 13 | Muy atractivo pero alta complejidad: requiere Elasticsearch + embeddings + integraciones con fuentes externas (LinkedIn API, GitHub). Valor alto en sourcing proactivo. Mejor posicionar tras infraestructura de IA (US-2.2). |
| 13 | US-3.3 | Scorecards predictivas con patrones historicos | 4 | 4 | 1.00 | 8 | Diferenciador potente pero necesita datos historicos para funcionar bien. Requiere modelo ML predictivo entrenado. Valor real crece con el tiempo (mas datos = mejores predicciones). Riesgo de baja precision inicial. |
| 14 | US-3.2 | Video-entrevistas asincronas con analisis IA | 3 | 5 | 0.60 | 13 | Complejidad muy alta: streaming de video, transcripcion, analisis de sentimiento, almacenamiento masivo. Valor moderado (existen herramientas especializadas integrables). Candidata a integracion vs build. |
| 15 | US-2.3 | Deteccion de candidatos pasivos | 3 | 5 | 0.60 | 8 | Valor interesante pero requiere modelo predictivo de cambio laboral con datos externos dificiles de obtener. Alta complejidad + incertidumbre en la precision del modelo. Mejor como feature premium en fases posteriores. |

### Propuesta de release plan

#### MVP (Sprint 1-4) — Fundamentos + IA core
| Sprint | Stories | SP Total | Objetivo |
|---|---|---|---|
| Sprint 1 | US-5.1 (Pipeline editor) | 13 | Base operativa: sin pipelines no hay ATS |
| Sprint 2 | US-1.1 (Job posting IA) + US-1.2 (Deteccion sesgo) | 13 | Primera experiencia de IA nativa |
| Sprint 3 | US-4.1 (Panel unificado) + US-4.2 (Comentarios en vivo) | 13 | Colaboracion real-time funcional |
| Sprint 4 | US-2.2 (Scoring semantico) + US-1.3 (Templates) | 18 | Motor de IA para screening + quick win |

**Entregable MVP**: un ATS funcional donde el reclutador crea posiciones asistido por IA, los candidatos reciben scoring automatico, y reclutador + hiring manager colaboran en tiempo real.

#### Release 2 (Sprint 5-7) — Automatizacion + Eficiencia
| Sprint | Stories | SP Total | Objetivo |
|---|---|---|---|
| Sprint 5 | US-5.2 (Triggers automaticos) | 8 | Pipeline cobra vida: avance automatico |
| Sprint 6 | US-5.3 (Scheduling automatico) + US-3.1 (Pre-screening) | 16 | Eliminar tareas manuales del reclutador |
| Sprint 7 | US-4.3 (Decision Room) | 13 | Toma de decisiones estructurada |

**Entregable R2**: automatizacion completa del flujo, scheduling sin friccion y deliberacion colaborativa.

#### Release 3 (Sprint 8-10) — Inteligencia avanzada
| Sprint | Stories | SP Total | Objetivo |
|---|---|---|---|
| Sprint 8 | US-2.1 (Busqueda lenguaje natural) | 13 | Sourcing potenciado por IA |
| Sprint 9 | US-3.3 (Scorecards predictivas) | 8 | Predicciones basadas en historico |
| Sprint 10 | US-3.2 (Video-entrevistas) + US-2.3 (Candidatos pasivos) | 21 | Features premium avanzadas |

**Entregable R3**: inteligencia avanzada con predicciones, sourcing proactivo y video-entrevistas con IA.

---

## Tickets de Trabajo — US-1.1: Generacion asistida de job posting con IA

### TK-1.1.1: API endpoint para creacion de posicion (Backend)

**Tipo:** Backend
**Estimacion:** 3 SP
**Prioridad:** Bloqueante (sin esto no hay flujo)
**Dependencias:** Ninguna

**Descripcion:**
Crear el endpoint REST `POST /api/v1/job-positions` en el Recruitment Service que reciba los datos basicos de una nueva posicion (titulo, descripcion breve, departamento, hiring manager, tipo de contrato, ubicacion) y persista la entidad `JobPosition` en estado `draft` en PostgreSQL.

**Tareas tecnicas:**
- Definir schema de request/response (OpenAPI)
- Implementar endpoint en el controller con validaciones (titulo obligatorio, descripcion minimo 50 caracteres)
- Crear migracion de base de datos para la tabla `job_positions` (si no existe)
- Implementar repositorio con operaciones CRUD
- Publicar evento `JobPositionCreated` en Kafka
- Tests unitarios del servicio + tests de integracion del endpoint

**Criterios de aceptacion:**
- El endpoint responde 201 con la posicion creada incluyendo `id` generado
- Valida campos obligatorios y devuelve 400 con errores descriptivos si faltan
- La posicion se persiste en estado `draft`
- El evento `JobPositionCreated` se publica correctamente en Kafka
- Cobertura de tests >= 80%

---

### TK-1.1.2: Integracion con Claude API para generacion de job posting (Backend - AI Service)

**Tipo:** Backend / IA
**Estimacion:** 5 SP
**Prioridad:** Critica
**Dependencias:** TK-1.1.1

**Descripcion:**
Implementar el componente `Job Posting Generator` en el AI Service que reciba una descripcion breve + titulo del rol y genere un job posting completo usando Claude API. Incluye: disenar el prompt engineering, implementar el cliente LLM, y exponer el resultado como evento y como endpoint sincrono.

**Tareas tecnicas:**
- Disenar y optimizar el prompt para Claude API (incluir: titulo optimizado, responsabilidades, competencias requeridas/deseables, rango salarial)
- Implementar cliente Claude API con manejo de errores, reintentos (3 max) y timeout (30s)
- Crear endpoint sincrono `POST /api/v1/ai/generate-job-posting` para preview en UI
- Implementar consumer Kafka que escuche `JobPositionCreated` y genere automaticamente
- Publicar evento `JobPostingGenerated` con el contenido generado
- Implementar cache en Redis para evitar regeneraciones duplicadas
- Tests unitarios con mock de Claude API + test de integracion

**Criterios de aceptacion:**
- El posting generado contiene las 4 secciones: titulo, responsabilidades, competencias, salario
- Tiempo de respuesta del endpoint sincrono < 10 segundos (p95)
- Si Claude API falla, el sistema reintenta y si persiste, devuelve error descriptivo sin bloquear la creacion de la posicion
- El rango salarial sugerido se basa en el contexto proporcionado (departamento, ubicacion, seniority)
- Cache funcional: misma peticion en < 5 min devuelve resultado cacheado

---

### TK-1.1.3: Pantalla de creacion de posicion con formulario basico (Frontend)

**Tipo:** Frontend
**Estimacion:** 3 SP
**Prioridad:** Critica
**Dependencias:** TK-1.1.1

**Descripcion:**
Implementar en la SPA (React) la pantalla de creacion de nueva posicion con el formulario de datos basicos: titulo del rol, descripcion breve (textarea), departamento (selector), hiring manager (selector), tipo de contrato, ubicacion y politica de remoto. Incluir validaciones en cliente y conexion con el endpoint del backend.

**Tareas tecnicas:**
- Crear ruta `/positions/new` y componente `CreatePositionPage`
- Implementar formulario con React Hook Form + validaciones (titulo requerido, descripcion >= 50 chars)
- Selectores de departamento y hiring manager con busqueda (cargados via API)
- Conectar con `POST /api/v1/job-positions`
- Manejo de estados: loading, error, success con feedback visual
- Responsive (desktop + tablet)
- Tests de componente con React Testing Library

**Criterios de aceptacion:**
- El formulario valida en cliente antes de enviar y muestra errores inline
- Al enviar exitosamente, redirige a la vista de edicion del job posting generado
- Los selectores cargan datos reales de departamentos y usuarios con rol `hiring_manager`
- Funciona correctamente en Chrome, Firefox y Safari

---

### TK-1.1.4: Boton "Generar con IA" y visualizacion del borrador (Frontend)

**Tipo:** Frontend
**Estimacion:** 5 SP
**Prioridad:** Critica
**Dependencias:** TK-1.1.2, TK-1.1.3

**Descripcion:**
Implementar el boton "Generar con IA" en la pantalla de creacion/edicion de posicion que invoque al AI Service y muestre el borrador generado en un editor estructurado por secciones (titulo, responsabilidades, competencias, salario). Cada seccion debe ser editable individualmente y debe permitir regenerar secciones individuales.

**Tareas tecnicas:**
- Boton "Generar con IA" con estado loading (spinner + indicador de progreso)
- Llamada al endpoint `POST /api/v1/ai/generate-job-posting`
- Renderizar resultado en editor por secciones con formato rich-text (Markdown o WYSIWYG ligero)
- Cada seccion: editable manualmente + boton "Regenerar esta seccion"
- Indicar visualmente que secciones son generadas por IA vs editadas manualmente
- Persistir borrador con `PUT /api/v1/job-positions/:id` al guardar
- Tests de componente

**Criterios de aceptacion:**
- Al pulsar "Generar con IA" aparece un indicador de carga y el resultado se muestra en < 10s
- El Reclutador puede editar cualquier seccion sin perder el contenido de las demas
- Al regenerar una seccion individual, solo se reemplaza esa seccion
- El borrador se puede guardar en cualquier momento (parcial o completo)
- Si la generacion falla, se muestra un mensaje de error con opcion de reintentar

---

### TK-1.1.5: Enriquecimiento con datos contextuales (departamento y posiciones previas) (Backend)

**Tipo:** Backend
**Estimacion:** 3 SP
**Prioridad:** Media
**Dependencias:** TK-1.1.2

**Descripcion:**
Enriquecer el prompt de generacion de job posting con datos contextuales: informacion del departamento (sector, tamano equipo), posiciones previas similares en la empresa (si existen), y datos de mercado (ubicacion, tipo de contrato). Cuando el Reclutador no proporcione ubicacion o tipo de contrato, el sistema debe inferirlos y marcarlos como sugerencias.

**Tareas tecnicas:**
- Query para obtener posiciones previas similares (titulo similar + mismo departamento, status `filled`)
- Query para obtener datos del departamento y empresa
- Enriquecer el contexto del prompt con estos datos
- Marcar campos inferidos con flag `is_suggested: true` en la respuesta
- Tests unitarios de la logica de enriquecimiento

**Criterios de aceptacion:**
- Si existen posiciones previas similares, el prompt incluye datos de las 3 mas recientes
- Los campos no proporcionados por el usuario se rellenan con inferencias marcadas como `is_suggested`
- El enriquecimiento no anade mas de 1 segundo al tiempo total de generacion
- Si no hay datos de contexto disponibles, la generacion funciona igualmente con el input basico

---

### TK-1.1.6: Indicador visual de campos sugeridos por IA en el frontend (Frontend)

**Tipo:** Frontend
**Estimacion:** 2 SP
**Prioridad:** Media
**Dependencias:** TK-1.1.4, TK-1.1.5

**Descripcion:**
Mostrar en la UI un indicador visual diferenciado para los campos que han sido inferidos/sugeridos por la IA (ej: ubicacion, tipo de contrato, rango salarial) vs los proporcionados por el usuario. El Reclutador debe poder identificar rapidamente que valores son sugerencias editables.

**Tareas tecnicas:**
- Icono/badge "Sugerido por IA" junto a campos con `is_suggested: true`
- Tooltip explicativo al hacer hover ("Este valor fue sugerido por IA basandose en posiciones similares de tu departamento")
- Al editar un campo sugerido, el indicador desaparece (pasa a ser dato del usuario)
- Estilo visual coherente con el design system
- Tests de componente

**Criterios de aceptacion:**
- Los campos sugeridos son visualmente distinguibles de los proporcionados por el usuario
- El tooltip explica de donde viene la sugerencia
- Al modificar un campo sugerido, pierde la marca de "sugerido"
- Accesible (ARIA labels para el badge)

---

### Resumen de tickets US-1.1

| Ticket | Titulo | Tipo | SP | Dependencias | Prioridad |
|---|---|---|---|---|---|
| TK-1.1.1 | API endpoint creacion de posicion | Backend | 3 | - | Bloqueante |
| TK-1.1.2 | Integracion Claude API para generacion | Backend/IA | 5 | TK-1.1.1 | Critica |
| TK-1.1.3 | Pantalla creacion de posicion (formulario) | Frontend | 3 | TK-1.1.1 | Critica |
| TK-1.1.4 | Boton "Generar con IA" + editor de borrador | Frontend | 5 | TK-1.1.2, TK-1.1.3 | Critica |
| TK-1.1.5 | Enriquecimiento con datos contextuales | Backend | 3 | TK-1.1.2 | Media |
| TK-1.1.6 | Indicador visual de campos sugeridos | Frontend | 2 | TK-1.1.4, TK-1.1.5 | Media |
| | **Total** | | **21** | | |

### Diagrama de dependencias

```
TK-1.1.1 (API posicion)
   |
   +---> TK-1.1.2 (Claude API) ---> TK-1.1.5 (Contexto) --+
   |         |                                               |
   +---> TK-1.1.3 (Formulario)                              v
             |                                         TK-1.1.6 (UI sugeridos)
             v                                               ^
        TK-1.1.4 (Generar con IA + editor) -----------------+
```

### Secuenciacion sugerida

- **Semana 1**: TK-1.1.1 (backend) + TK-1.1.3 (frontend) en paralelo
- **Semana 2**: TK-1.1.2 (IA) + TK-1.1.4 (frontend generar) — el frontend puede usar mock mientras el backend avanza
- **Semana 3**: TK-1.1.5 (contexto) + TK-1.1.6 (UI sugeridos) + integracion end-to-end y QA
