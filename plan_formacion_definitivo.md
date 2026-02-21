# Plan de Formación — Arquitecto de Agentes AI
### Versión definitiva: el único humano en la estructura

---

> **Perfil:** Application Manager con experiencia en sistemas, que opera con AI como copiloto. No pica código desde cero: diseña, dirige a la AI, prueba y aprueba. Orientado a consultoría y producto propio para startups digitales.
>
> **Filosofía:** Sin métrica no hay progreso. Sin contratos no hay fiabilidad. Sin observabilidad no hay depuración. El código lo genera la AI. Las decisiones de arquitectura, los criterios de calidad y la capacidad de detectar fallos son tuyos y no se pueden delegar.

---

## Reglas de oro (desde el día 1)

**1. Si no hay métrica, no hay progreso.**
Cada bloque termina con métricas mínimas definidas antes de empezar: tasa de éxito, fallos por tipo, latencia, coste. Sin ellas, "funciona" es una opinión, no un dato.

**2. Todo output importante tiene contrato.**
Contrato = schema (Pydantic / JSON Schema) + validación. Si el agente devuelve algo que no cumple el schema, el sistema falla de forma ruidosa. Un fallo ruidoso es manejable. Un fallo silencioso en producción no lo es.

**3. Acción irreversible = checkpoint humano.**
Enviar email, escribir en base de datos, generar informe oficial, ejecutar pago. Ninguna acción irreversible sin gate humano hasta tener histórico suficiente para confiar en el comportamiento del agente en ese punto específico.

**4. "Funciona una vez" no es fiabilidad.**
Un sistema fiable es el que funciona de forma predecible, falla de forma ruidosa cuando falla, y tiene métricas que lo demuestran. Todo lo demás es una demo.

---

## Stack recomendado

- **Lenguaje:** Python 3.12
- **Orquestación:** LangGraph
- **Validación:** Pydantic
- **Persistencia:** SQLite (mínimo) → Postgres (producción)
- **Observabilidad:** LangSmith o LangFuse + logs estructurados
- **RAG:** FAISS/Chroma + BM25 opcional + reranker opcional
- **Tests:** pytest + golden tests
- **Estructura de repositorio:** `src/`, `tests/`, `data/`, `docs/`

> La AI genera el código. Tu trabajo es dirigir la generación con precisión y saber leer lo que produce.

---

## Glosario mínimo

- **LLM:** Large Language Model. Predice texto, no razona en sentido formal.
- **Agente:** Sistema que decide acciones en bucle (observa → razona → actúa → evalúa → replantea).
- **Workflow:** Secuencia fija de pasos. Menos autonomía, más predecibilidad.
- **RAG:** Retrieval-Augmented Generation. Ancla las respuestas del LLM a fuentes externas verificables.
- **Tool / Function calling:** Funciones externas que el LLM invoca con parámetros estructurados.
- **MCP:** Model Context Protocol. Estandariza cómo conectar herramientas y contexto a un agente.
- **CI:** Continuous Integration. Pipeline automático que ejecuta tests en cada cambio.
- **Eval:** Evaluación automática + humana del rendimiento del sistema.
- **Observabilidad:** Logs, trazas y métricas para depurar y medir.
- **Fallo silencioso:** El agente completa la tarea con confianza pero el resultado es incorrecto.
- **Fallo ruidoso:** El agente reporta explícitamente que no puede completar la tarea.

---

## Estructura del programa

**Duración estimada:** 16-22 semanas a 5-6 horas semanales.
**Ritmo:** Cada bloque se domina antes de avanzar al siguiente.
**Criterio de dominio:** No "lo entiendo" sino "puedo explicarlo, diseñarlo, dirigir su construcción y detectar cuando falla".

Cada bloque incluye:
- Conocimientos a dominar
- Cómo trabaja el binomio tú/AI en este bloque
- Entregables obligatorios (1 de diseño + 1 operativo)
- Criterios de aprobación
- Errores típicos y cómo detectarlos

---

# BLOQUE 0 — Mentalidad y límites del pensamiento agéntico
**Duración estimada: 2-3 semanas**

> El bloque que más se salta la gente y el que más deformaciones genera. Sin él, aprendes herramientas sin saber por qué existen ni cuándo no usarlas.

---

### Conocimientos

**Los tres niveles de implementación**

El *Chatbot* tiene arquitectura lineal: Recibe → Procesa → Responde. No tiene memoria entre conversaciones salvo que se la des explícitamente. No actúa sobre el entorno. Su limitación no es la inteligencia, es la arquitectura.

La *Automatización* tiene arquitectura de árbol de decisión rígido: Si-Esto-Entonces-Aquello. Es eficiente y predecible cuando el entorno no cambia. Su fragilidad es estructural: si el entorno cambia aunque sea un 1%, el sistema rompe o, peor, sigue funcionando pero devolviendo resultados incorrectos sin avisarte.

El *Agente* tiene arquitectura de bucle de razonamiento: Observa → Razona → Actúa → Evalúa → Replantea. La diferencia clave no es la inteligencia, es la capacidad de replantear. Eso lo hace potente e impredecible si no está bien diseñado.

> Pregunta antes de proponer cualquier solución: ¿el problema cambia con el tiempo o el entorno es estable? Si el entorno es estable, una automatización es mejor que un agente: más barata, más predecible, más fácil de mantener.

**Anatomía del razonamiento en LLMs**

Un LLM no piensa: predice cuál es el siguiente token más probable dado el contexto. Cuando no tiene información suficiente, no se detiene, genera la continuación más probable, que puede ser incorrecta. Esta es la raíz de las alucinaciones, no un bug parcheable sino una consecuencia de la arquitectura.

El Chain of Thought mejora la calidad de respuestas complejas pero no elimina las alucinaciones. CoT es una herramienta de mejora, no una garantía de fiabilidad.

El efecto *Lost in the Middle*: los LLMs prestan más atención al principio y al final del contexto. Lo que está en el medio tiene alta probabilidad de ser ignorado aunque sea relevante. Más tokens no significa más atención.

Los controles sobre alucinaciones son tres con efectos distintos: el system prompt puede instruir al modelo para expresar incertidumbre (ayuda, no garantiza); la temperatura controla variabilidad, no alucinaciones (temperatura 0 alucina con total confianza); el grounding con fuentes externas es el más efectivo porque ancla las respuestas a información verificable. Ninguno elimina el problema. Los tres juntos lo hacen manejable.

**Fallos silenciosos vs. fallos ruidosos**

Un fallo ruidoso es cuando el agente dice "no puedo hacer esto" o produce un output claramente incoherente. Lo ves, lo corriges.

Un fallo silencioso es cuando el agente completa la tarea con total confianza y el output parece correcto pero está mal. En un sistema de inspección de tuberías: el agente genera un informe que dice "dentro de norma" cuando no lo está, con formato correcto y lenguaje técnico adecuado, sin ninguna señal de alerta.

Los fallos silenciosos son el riesgo real en producción sin equipo técnico detrás. Todo el diseño de evaluación y validación del programa existe principalmente para detectarlos.

> Pregunta de diseño para cada nodo del agente: si este paso falla, ¿me enteraré?

**Incertidumbre controlada**

Las señales para estimar el nivel de confianza de una respuesta: ¿el agente cita una fuente concreta o responde en general?, ¿la respuesta es consistente si haces la misma pregunta con distinta formulación?, ¿el agente expresa alguna duda o responde con total seguridad donde la incertidumbre sería esperable? Un agente que nunca duda es más peligroso que uno que duda con frecuencia.

**El perímetro del agente**

El *system prompt* es la constitución del agente: qué puede hacer, qué no, cómo expresar incertidumbre, cuándo parar y pedir validación humana, qué formato deben tener los outputs. Es tu principal mecanismo de control determinista sobre un sistema probabilístico. Dominarlo es ingeniería de restricciones, no redacción.

Las *herramientas* convierten al agente de hablador en actor. Cada herramienta amplía su capacidad de hacer cosas útiles y también su capacidad de hacer cosas incorrectas. El diseño del conjunto de herramientas es una decisión de arquitectura.

*Human-in-the-loop* es un punto de diseño concreto: en qué momentos del flujo el agente pausa y espera validación. Criterio: ¿esta acción es irreversible?

---

### Cómo trabajas tú / AI en este bloque

Este bloque es fundamentalmente tuyo. No hay código que generar. Lo que construyes son marcos mentales y criterios de decisión. La AI te sirve como interlocutor para poner a prueba tus razonamientos, no como generador de entregables.

---

### Entregables

**Entregable 1 — Diseño:** Matriz de decisiones "¿agente, automatización o chatbot?" con criterios explícitos y ejemplos de tu propio entorno profesional. Incluye una columna de gates de seguridad por tipo de tarea y nivel de riesgo.

**Entregable 2 — Operativo:** Documento de una página que describe tres versiones de solución para el caso de uso de inspección de tuberías NDT (ver reto de certificación). No es código, es arquitectura pura.

---

### Reto de certificación

**Escenario:** Tu empresa de NDT quiere modernizar su proceso de inspección de tuberías. Actualmente un inspector toma fotos, mide espesores con ultrasonido y escribe un informe de 10 páginas comparando datos con la normativa ASME.

**Parte 1:** Diseña tres versiones de solución: Chatbot, Automatización rígida y Agente AI. Para cada una, explica su arquitectura y qué "cerebro" toma las decisiones.

**Parte 2:** Describe qué pasa en cada versión cuando la normativa ASME cambia de 2023 a 2026.

**Parte 3:** Identifica al menos dos puntos en el flujo del agente donde podría producirse un fallo silencioso, explica por qué serían silenciosos, y propón qué mecanismo de detección usarías en cada uno.

---

### Criterios de aprobación

- Puedes explicar cuándo NO usar un agente con ejemplos concretos y justificación técnica.
- Puedes sentarte con el CTO de una startup y explicarle en 10 minutos por qué su chatbot actual no es un agente y qué tendría que cambiar para serlo.
- Identificas fallos silenciosos potenciales en un sistema que no has construido tú.

---

### Errores típicos

- "Agente para todo": proponer agentes donde una automatización sería más barata, predecible y fácil de mantener.
- Confundir "funciona en la demo" con "es fiable en producción".
- Creer que bajar la temperatura elimina las alucinaciones.
- Pensar que CoT garantiza razonamiento correcto.

---

# BLOQUE 1 — Grafos, estado y contratos
**Duración estimada: 3-4 semanas**

> El cerebro del sistema. Si no entiendes cómo fluye el estado entre agentes, todo lo demás son piezas sueltas.

---

### Conocimientos

**Grafos de estado: el modelo mental correcto**

Un grafo de estado es el mapa del sistema: quién hace qué, en qué orden, y qué condiciones determinan el siguiente paso. Los elementos fundamentales son los nodos (agentes o funciones que ejecutan algo), las aristas (la lógica que decide qué nodo viene después) y el estado (la información compartida que fluye entre nodos).

Los flujos lineales (A → B → C → fin) son frágiles en entornos variables porque no pueden corregir errores intermedios. Los flujos cíclicos permiten que un agente evalúe su propio output y decida si necesita repetir un paso. Esta capacidad de autocorrección es lo que hace útil a un agente en producción.

**El estado como producto**

El estado no es un diccionario sin estructura. Es un contrato: define exactamente qué información existe en cada momento del flujo, qué tipo tiene cada campo, y qué es obligatorio vs. opcional. Un estado difuso (dict sin schema) produce fallos silenciosos difíciles de rastrear.

El estado debe poder versionarse y evolucionar sin romper ejecuciones en curso. Eso requiere pensar en migraciones desde el principio, no cuando ya hay datos en producción.

**Idempotencia y checkpoints**

Un nodo es idempotente si ejecutarlo dos veces con el mismo input produce el mismo resultado sin efectos secundarios adicionales. Esto es crítico para la recuperación ante fallos: si un nodo falla a mitad, debe poder re-ejecutarse sin corromper el estado.

Los checkpoints son puntos del flujo donde el estado se persiste. Permiten retomar procesos interrumpidos y son la base para el Human-in-the-Loop: el proceso pausa, persiste el estado, y espera validación antes de continuar.

**Pydantic: validación estricta como red de seguridad**

Pydantic permite definir schemas estrictos para los inputs y outputs de cada nodo. Si un nodo devuelve algo que no cumple el schema, el sistema falla de forma ruidosa e inmediata en lugar de propagar datos incorrectos al siguiente nodo. Para el único humano en la estructura, esto es la primera línea de defensa contra los fallos silenciosos.

No necesitas escribir los schemas desde cero: la AI los genera. Necesitas saber leerlos, entender qué validan, y saber interpretar los errores de validación cuando ocurren.

**LangGraph: lectura e interpretación**

LangGraph es la implementación estándar de grafos de estado en Python. No necesitas programarlo desde cero, pero sí necesitas poder leer un grafo ya implementado e identificar: dónde está la lógica de decisión, dónde se modifica el estado, dónde podrían producirse bucles infinitos, y dónde están los puntos de fallo potencial.

---

### Cómo trabajas tú / AI en este bloque

Tú diseñas el grafo en papel o Excalidraw: nodos, aristas, estructura del estado, contratos de I/O por nodo, checkpoints. La AI implementa el grafo en LangGraph y los schemas en Pydantic. Tú lees el código generado, lo ejecutas, interpretas los logs y validas que el comportamiento coincide con tu diseño. Si no coincide, diagnosticas dónde diverge y rediriges a la AI.

---

### Entregables

**Entregable 1 — Diseño:** Diagrama del grafo con nodos, aristas y lógica de decisión. Schema del estado (campos, tipos, obligatorio/opcional). Contratos de I/O por nodo. Checkpoints identificados y justificados.

**Entregable 2 — Operativo:** Servicio o CLI que ejecuta el grafo `ingest → classify → plan → act → report` con logs estructurados por transición y persistencia de estado en SQLite. Generado por AI, ejecutado y validado por ti.

---

### Criterios de aprobación

- Cada nodo valida entrada y salida con schema Pydantic.
- Hay logs por transición y por fallo.
- Re-ejecutar el mismo proceso no corrompe el estado (idempotencia básica demostrada).
- Puedes leer el código generado por la AI e identificar dónde fallaría si un nodo recibe un input inesperado.
- Puedes diseñar en papel cualquier sistema multi-agente y explicar cada decisión de diseño.

---

### Errores típicos

- Estado difuso: pasar dicts sin schema entre nodos. Los fallos son imposibles de trazar.
- Debug a ojo sin trazas estructuradas. En un sistema con 5 nodos ya es inmanejable.
- Grafos sin condiciones de salida claras: bucles infinitos silenciosos.
- Asumir que Pydantic "arregla" la lógica incorrecta: valida estructura, no semántica.

---

# BLOQUE 2 — Contexto, memoria y RAG
**Duración estimada: 3-4 semanas**

> El problema más común que tienen los clientes sin saberlo: su agente no sabe lo que debería saber, o cree saber cosas que no sabe.

---

### Conocimientos

**Los tres tipos de memoria**

La *memoria de trabajo* es lo que el agente sabe en este momento: el contexto activo del proceso en curso. Desaparece cuando el proceso termina.

La *memoria episódica* es el historial de interacciones anteriores: lo que pasó en conversaciones o procesos previos. Requiere persistencia explícita.

La *memoria semántica* es el conocimiento del dominio: documentos, normas, manuales, bases de datos que el agente puede consultar. Es la base del RAG.

Confundir estos tres tipos genera errores de diseño frecuentes: dar al agente acceso a todos los documentos históricos cuando solo necesita el contexto de la tarea actual, o esperar que recuerde conversaciones anteriores sin haberle dado memoria episódica.

**Por qué RAG existe y por qué falla**

RAG ancla las respuestas del agente a fuentes de verdad externas actualizables. Sin RAG, el agente responde desde su entrenamiento, que tiene fecha de corte y no incluye tus documentos internos.

RAG falla por razones predecibles: chunking mal diseñado (fragmentos demasiado pequeños pierden contexto, demasiado grandes activan Lost in the Middle), embeddings inadecuados para el dominio, consultas mal formuladas que recuperan fragmentos irrelevantes, falta de citas que permitan verificar las respuestas.

**Chunking: cómo trocear sin perder contexto**

Las estrategias principales son: por tamaño fijo con overlap (simple pero pierde estructura), por estructura semántica (respeta párrafos y secciones), y por jerarquía del documento (mantiene la relación entre títulos, subtítulos y contenido). La elección depende del tipo de documento. No hay una estrategia universalmente correcta.

**Retrieval y re-ranking**

La búsqueda vectorial recupera fragmentos semánticamente similares a la pregunta. El problema es que "similar" no siempre significa "relevante para responder esto". El re-ranking filtra los resultados de la búsqueda para quedarse con los más pertinentes antes de enviárselos al LLM. Sin re-ranking, el agente recibe ruido junto con la información útil.

La combinación de búsqueda vectorial + BM25 (búsqueda por palabras clave exactas) cubre la mayoría de casos: la vectorial encuentra conceptos relacionados aunque no usen las mismas palabras, la BM25 asegura que términos técnicos específicos no se pierdan.

**"No sé" es una respuesta válida**

Un sistema RAG bien diseñado tiene una tasa de "no sé" mayor que cero. Si el corpus no contiene la respuesta, el agente debe decirlo en lugar de inventar. Una tasa de "no sé" del 0% en un sistema real es una señal de alerta, no de calidad.

**Evaluación con RAGAS**

Las métricas clave: fidelidad (¿la respuesta está basada en los documentos recuperados o el modelo está inventando?), relevancia de la respuesta (¿responde a lo que se preguntó?), relevancia del contexto recuperado (¿los fragmentos recuperados son pertinentes?). Sin estas métricas, no sabes si tu RAG está funcionando o fallando silenciosamente.

**Cuándo un RAG básico es suficiente**

GraphRAG con Neo4j es poderoso para casos donde las relaciones entre entidades importan tanto como el contenido. Tiene alta complejidad de implementación y mantenimiento. Para la mayoría de casos, RAG híbrido (vectores + BM25) con buen chunking y re-ranking resuelve el 80% del problema. GraphRAG entra cuando haya un caso concreto que lo justifique, no antes.

---

### Cómo trabajas tú / AI en este bloque

Tú diseñas la arquitectura del pipeline RAG: estrategia de chunking, tipo de retrieval, si hay re-ranking, cómo se citan las fuentes. La AI implementa el pipeline. Tú construyes el golden set de preguntas y respuestas esperadas (esto no lo puede hacer la AI: requiere tu conocimiento del dominio). Tú ejecutas la evaluación e interpretas los resultados.

---

### Entregables

**Entregable 1 — Diseño:** Pipeline RAG documentado con decisiones justificadas: estrategia de chunking (tamaño, overlap, método), tipo de retrieval (vectorial, BM25, híbrido), top-k, uso de re-ranking, formato de citas.

**Entregable 2 — Operativo:** Endpoint o CLI de Q&A sobre un corpus real (documentos de tu entorno profesional) con citas verificables (ID de documento + fragmento). Golden set mínimo de 30 preguntas con respuestas esperadas. Evaluación automática con métricas básicas de RAGAS.

---

### Criterios de aprobación

- Las respuestas incluyen citas verificables: ID de documento y fragmento de origen.
- La tasa de "no sé" es mayor que cero (el sistema no inventa cuando no tiene datos).
- Puedes diagnosticar por qué un sistema RAG existente falla sin tocar el código.
- Puedes explicarle a un cliente por qué su chatbot que "busca en los documentos" está fallando y qué habría que cambiar.

---

### Errores típicos

- RAG que "cita" pero el fragmento citado no soporta la respuesta.
- Contestar con confianza cuando el corpus no contiene la información.
- Chunking por tamaño fijo en documentos con estructura compleja (tablas, normas técnicas).
- Golden set construido por la AI en lugar de por el experto del dominio.

---

# BLOQUE 3 — Herramientas, MCP y conexión al mundo real
**Duración estimada: 3-4 semanas**

> Aquí el agente deja de ser una demo y empieza a ser un producto. También es donde puede hacer daño real si no está bien diseñado.

---

### Conocimientos

**Tool calling: de hablar a actuar**

Tool calling es el mecanismo por el que un LLM decide usar una función externa. El modelo no ejecuta la función: decide llamarla con parámetros específicos en JSON, y el sistema externo la ejecuta. La calidad del tool calling depende de cómo están descritas las herramientas: si la descripción es ambigua, el modelo las usará de forma incorrecta con total confianza.

**Diseño de herramientas: el perímetro de riesgo**

Cada herramienta que le das a un agente es una decisión de riesgo. Las preguntas de diseño obligatorias: ¿acceso de lectura, escritura o ambos?, ¿qué pasa si se usa con parámetros incorrectos?, ¿el error sería reversible o irreversible?, ¿necesita checkpoint humano antes de ejecutarse?, ¿tiene timeout definido?, ¿los errores están tipificados o devuelve errores genéricos?

Un error genérico devuelto por una herramienta es una invitación al LLM para que lo interprete libremente, lo cual produce fallos silenciosos. Los errores deben ser tipificados y explícitos.

**Sandboxing y principio de mínimo privilegio**

Dar al agente solo los permisos que necesita para su tarea específica. Un agente que genera informes no necesita acceso de escritura a la base de datos. Un agente que busca en documentos no necesita acceso a la red. El perímetro de permisos define el perímetro de daño posible cuando algo falla.

Los sandboxes aíslan la ejecución del código del agente para que no pueda afectar sistemas críticos fuera de su perímetro definido.

**MCP: criterio antes que adopción**

MCP estandariza cómo conectar herramientas y contexto a un agente. En lugar de integraciones ad-hoc para cada sistema, define un protocolo común. Lo que debes dominar: qué expone un servidor MCP, cómo lo descubre y consume el agente, cómo se controlan los permisos.

Pero MCP no siempre es la respuesta correcta. Cuándo sí: múltiples herramientas que necesitan descubrimiento dinámico, interoperabilidad entre sistemas de distintos vendors, equipos que van a mantener las integraciones de forma independiente. Cuándo no: una o dos integraciones simples con sistemas que controlas, necesidad de latencia mínima, control fino de la lógica de integración. Adoptar MCP por defecto sin este criterio añade complejidad sin valor.

**Práctica obligatoria de este bloque**

Este es el único bloque donde tocas algo práctico directamente tú, sin que la AI lo haga por ti: configura un servidor MCP conectado a tu sistema de archivos local usando Claude Desktop o Cursor. No para implementarlo desde cero, sino para ver desde dentro cómo fluye la información entre el agente y la herramienta. Una hora de experimentación directa vale más que tres de lectura.

---

### Cómo trabajas tú / AI en este bloque

Tú diseñas el spec de cada herramienta: contrato de inputs/outputs, errores tipificados, permisos, timeouts, si necesita checkpoint humano. La AI implementa las herramientas y los tests. Tú ejecutas los tests, verificas los casos de error, y validas que el comportamiento coincide con el spec. La configuración del servidor MCP la haces tú directamente.

---

### Entregables

**Entregable 1 — Diseño:** Spec de herramientas con contrato completo (inputs, outputs, errores tipificados, permisos, timeouts). Decisión justificada de MCP vs. integración directa para cada herramienta. Diagrama de arquitectura de integración con sistemas externos, tipo de acceso por conexión, riesgos de seguridad y checkpoints.

**Entregable 2 — Operativo:** Tres herramientas reales implementadas e integradas en el grafo del Bloque 1: file reader controlado (solo carpeta `data/`), búsqueda en documentos, generador de borrador (no envía, solo genera). Suite de tests con pytest que cubre errores comunes: fichero inexistente, formato inválido, timeout, input fuera de contrato. Demo funcional de servidor MCP con logs y tests básicos.

---

### Criterios de aprobación

- Si una herramienta falla, el sistema lo reporta sin que el LLM maquille el error.
- Los tests cubren errores comunes y no solo el happy path.
- Puedes explicar con ejemplos concretos cuándo MCP aporta y cuándo añade complejidad sin valor.
- Puedes diseñar la arquitectura de integración de un agente con los sistemas de una startup y defender los límites de seguridad de cada conexión.

---

### Errores típicos

- "La tool devuelve algo raro y el LLM lo maquilla": el agente interpreta errores como datos válidos.
- No distinguir error de "resultado vacío": son dos cosas diferentes que requieren tratamiento diferente.
- Meter MCP por defecto sin evaluar si aporta valor en el caso concreto.
- Perder control de permisos y auditoría al añadir integraciones.

---

# BLOQUE 4 — Evaluación, observabilidad y CI básico
**Duración estimada: 3-4 semanas**

> Aquí es donde te separas de los entusiastas. Si no se puede medir, no es ingeniería. Si no se puede depurar, no es producción.

---

### Conocimientos

**Evaluación por capas**

La evaluación determinista cubre lo que tiene respuesta correcta verificable: parsers, formatos, cálculos, validaciones de schema. Es barata, rápida y no requiere LLM.

La evaluación semántica con LLM-as-a-Judge usa un modelo potente (Claude Opus, GPT-4o) para evaluar si un modelo más barato (Haiku, Llama) está haciendo bien su trabajo en dimensiones como fidelidad, relevancia y coherencia. Solo se usa donde no hay ground truth determinista.

La evaluación humana se reserva para casos críticos y para construir y validar el golden set. No escala, pero es la única fuente de verdad para calibrar los otros dos niveles.

**Golden set: tu referencia de calidad**

Un golden set es un conjunto de 30-50 pares de pregunta y respuesta perfecta para tu caso de uso específico. Construirlo requiere tu conocimiento del dominio, no puede delegarse a la AI. Es tu red de seguridad: cada vez que modificas el sistema, lo ejecutas contra el golden set para verificar que no has empeorado nada. Sin golden set, cada cambio es un salto de fe.

**Canary tests: los casos que no pueden fallar nunca**

Los canary tests son 5-10 casos críticos que representan los comportamientos fundamentales del sistema. Si un canary falla, algo roto merece atención inmediata independientemente de las métricas generales. Se ejecutan en cada cambio.

**Tracing: ver qué pensó el agente**

El tracing registra paso a paso lo que hizo el agente: qué herramientas llamó, qué recuperó del RAG, qué razonamiento intermedio generó, cuánto tardó cada paso, cuánto costó. Para el único humano en la estructura, el tracing no es opcional: es el único mecanismo para entender qué salió mal cuando el agente produce un resultado incorrecto.

**Métricas operativas**

Latencia por nodo, coste por ejecución (tokens), tasa de fallos por tipo (tool error, validation error, timeout), tasa de loops, tokens por respuesta. Sin estas métricas, no sabes si el sistema es viable en producción ni dónde están los cuellos de botella.

**Optimización de costes**

Modelos pequeños y baratos para tareas simples: clasificación, extracción de datos estructurados, formateo, validación. Modelos potentes y caros solo para razonamiento complejo y decisiones críticas. Sin esta estrategia, el coste operativo escala de forma no lineal con el uso.

**CI básico: tu red de seguridad ante cambios**

CI es el mecanismo que verifica automáticamente que un cambio no ha roto nada antes de desplegarlo. Para tu perfil: qué es un pipeline de tests automáticos, cómo se ejecuta el golden set como parte del pipeline, cómo se interpretan los resultados (qué métricas han mejorado, cuáles han empeorado, cuáles son aceptables), y cómo se detecta una regresión. La AI implementa el pipeline. Tú tienes que saber leer si dice que todo está bien o si está mintiendo.

---

### Cómo trabajas tú / AI en este bloque

Tú defines los criterios de evaluación: qué se mide, cómo, cuáles son los umbrales de aceptación, qué es un canary test. Tú construyes el golden set (no la AI). La AI implementa el `eval_runner.py`, el pipeline de CI y el dashboard de métricas. Tú ejecutas, lees los reportes e interpretas si los resultados tienen sentido dado tu conocimiento del dominio.

---

### Entregables

**Entregable 1 — Diseño:** Matriz de evaluación: qué se mide en cada capa (determinista, semántica, humana), cómo se mide, umbrales mínimos aceptables, alertas. Golden set de mínimo 30 casos construido por ti. Lista de 5 canary tests críticos con justificación.

**Entregable 2 — Operativo:** `eval_runner.py` que ejecuta golden set + canary tests, genera reporte estructurado y falla automáticamente si baja de umbral. Tracing activo en LangSmith o LangFuse con logs por transición. Pipeline CI básico que ejecuta la evaluación en cada cambio de código.

---

### Criterios de aprobación

- Un cambio que rompe la calidad es detectado automáticamente antes de llegar a producción.
- Los logs trazan "por qué falló" y no solo "falló".
- Puedes modificar un parámetro del agente y demostrar con métricas si esa modificación mejoró o empeoró el comportamiento.
- Las métricas están conectadas a decisiones: hay umbrales definidos que disparan acciones concretas.

---

### Errores típicos

- Evaluación basada en sensaciones: "parece que responde bien".
- Métricas sin umbrales: recopilar datos que no se conectan a ninguna decisión.
- Golden set construido por la AI: valida que la AI es consistente, no que el sistema es correcto.
- CI que siempre pasa verde: umbrales demasiado bajos o tests triviales.

---

# BLOQUE 5 — Diseño de producto y venta técnica
**Duración estimada: 2-3 semanas**

> Saber construir y saber vender son habilidades distintas. Con startups, la venta es técnica: te compran si confían en que sabes lo que haces y en que no les vas a prometer lo que no puedes cumplir.

---

### Conocimientos

**Diagnóstico antes de propuesta**

El error más común al vender soluciones agénticas es proponer la arquitectura antes de entender el problema real. Las preguntas de diagnóstico obligatorias: ¿qué proceso específico está fallando y por qué?, ¿el problema es de variabilidad (un agente ayuda) o de volumen (una automatización basta)?, ¿qué sistemas tienen actualmente y qué nivel de integración es factible?, ¿quién va a supervisar el sistema después de la entrega?, ¿tienen capacidad técnica para mantenerlo o necesitan que lo mantengas tú?

**Dimensionamiento de soluciones**

Una propuesta agéntica para una startup debe incluir: el alcance técnico en lenguaje no técnico, las integraciones necesarias y su complejidad, las métricas de éxito que el cliente puede entender y tú puedes medir, el coste operativo estimado (tokens, infraestructura, mantenimiento mensual), y el modelo de supervisión post-entrega.

**Anti-promesas: lo que NO hace el sistema**

La diferencia entre un consultor de confianza y un vendedor de humo es la lista explícita de limitaciones. Qué no puede hacer el agente, qué tipos de input lo harán fallar, qué pasa cuando falla, cuánto cuesta en producción si el uso escala. Las startups técnicas valoran la honestidad sobre las limitaciones más que las promesas sobre las capacidades.

**La propuesta de una página**

Problema identificado (dos líneas). Solución propuesta con arquitectura en alto nivel sin jerga. Métricas de éxito (tres o cuatro, concretas y medibles). Coste estimado en rango. Limitaciones explícitas. Modelo de supervisión post-entrega. Siguientes pasos. Si no cabe en una página, la propuesta es demasiado compleja para ser la primera conversación.

**La demo repetible**

Una demo que no es repetible no es una demo, es una actuación. El criterio: ¿puede ejecutarse en 5 minutos por alguien que no la ha visto antes, con documentación suficiente para instalarlo y usarlo sin tu presencia?

---

### Cómo trabajas tú / AI en este bloque

Este bloque es tuyo. La AI puede ayudarte a refinar el lenguaje de las propuestas y a verificar que la arquitectura que describes es coherente con lo que has construido en los bloques anteriores. Pero el diagnóstico del cliente, la definición de métricas de éxito y la lista de anti-promesas requieren tu criterio, no el de la AI.

---

### Entregables

**Entregable 1 — Diseño:** One-pager de producto para el capstone: problema, usuario objetivo, propuesta de valor, arquitectura en alto nivel, métricas de éxito, limitaciones explícitas, coste operativo estimado, modelo de supervisión post-entrega.

**Entregable 2 — Operativo:** Demo repetible del capstone en 5 minutos. Documentación suficiente para que otro lo instale y use sin tu presencia. Checklist de riesgos completo.

---

### Criterios de aprobación

- Un CTO no técnico puede leer el one-pager y entender qué hace el sistema, qué no hace y cuánto cuesta.
- Un CTO técnico no puede rebatir las afirmaciones técnicas del one-pager.
- La demo es ejecutable en 5 minutos sin tu presencia.
- La lista de limitaciones es más larga que la lista de capacidades (señal de madurez, no de debilidad).

---

### Errores típicos

- Vender "AGI" en lugar de resolver un problema concreto y medible.
- No poner límites en la propuesta: te explota en soporte post-entrega.
- Demo que solo funciona con los datos exactos de la presentación.
- Propuesta técnica sin modelo de supervisión post-entrega: el cliente no sabe quién mantiene esto.

---

# Ejercicio Integrador — Capstone

### "Analista de documentos técnicos + generador de propuesta + checklist de riesgos"

Este ejercicio se realiza al terminar el Bloque 4, antes de entrar en el Bloque 5. Cubre los cinco bloques del programa. Tú lo usas en tu operación diaria. Lo muestras como portfolio a startups.

**Entrada:** PDFs o documentos técnicos, requisitos internos, notas del cliente.

**Salida:**
- Resumen estructurado con schema validado (Pydantic)
- Tabla de gaps y riesgos (determinista donde aplique)
- Borrador de propuesta o email (genera, no envía)
- Citas del RAG cuando usa documentos, con ID y fragmento

**Requisitos técnicos:**
- Grafo con estado persistente (LangGraph + SQLite)
- Mínimo 2 herramientas reales + RAG sobre corpus propio
- Evaluación: golden set mínimo de 20 casos + 5 canary tests
- Observabilidad: logs por transición + métricas de latencia y coste
- CI básico: `eval_runner.py` que falla si baja de umbral

**Requisitos de producto:**
- One-pager de venta (problema, valor, límites, coste, riesgos)
- Lista explícita de anti-promesas
- Demo repetible en 5 minutos con documentación de instalación
- Plan de supervisión post-entrega

---

# Checklist de calidad (antes de decir "listo")

- [ ] Cada nodo valida I/O con schema Pydantic
- [ ] No hay acción irreversible sin checkpoint humano
- [ ] Herramientas con timeouts, errores tipificados y tests
- [ ] RAG con citas verificables (ID documento + fragmento)
- [ ] Golden set + canary tests + umbrales definidos
- [ ] Logs y trazas útiles para depurar (no solo para registrar)
- [ ] `eval_runner.py` que falla automáticamente ante regresiones
- [ ] Documento de límites y anti-promesas
- [ ] Demo repetible y documentada
- [ ] One-pager de producto que un CTO técnico no pueda rebatir

---

# Lo que este programa no cubre (y por qué)

**GraphRAG con Neo4j:** Entra cuando haya un cliente con un caso de uso de relaciones entre entidades que lo justifique. Antes de ese momento, RAG híbrido bien implementado cubre el 80% de los casos con una fracción de la complejidad y el coste de mantenimiento.

**Optimización de infraestructura avanzada:** Delegable a la AI con las instrucciones correctas. Se aprende cuando haya un proyecto en producción que lo requiera, con contexto real.

**PydanticAI a nivel de implementación:** Los schemas los genera la AI. Lo que debes dominar es leerlos, entender qué validan e interpretar los errores de validación cuando ocurren.

**Arquitectura multi-tenant y sistemas de producción a escala:** Fuera del alcance de este programa. Entra cuando haya un producto con usuarios reales que lo requiera.

---

*Este programa es un documento vivo. La aparición de un cliente o caso de uso real durante la formación es motivo para reorganizar el orden de los bloques, no para desviar el programa. El objetivo no es completar módulos: es estar operativo para construir, vender y mantener sistemas agénticos reales.*
