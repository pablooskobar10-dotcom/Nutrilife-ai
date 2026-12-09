# Arquitectura de NutriLife

> Documento vivo. Describe cómo está pensado el sistema, por qué se han tomado las decisiones principales y qué queda abierto. Se actualiza al final de cada fase.

## Índice

1. [Objetivos y restricciones](#1-objetivos-y-restricciones)
2. [Visión general](#2-visión-general)
3. [Stack y decisiones](#3-stack-y-decisiones)
4. [Estructura del repositorio](#4-estructura-del-repositorio)
5. [Núcleo de dominio](#5-núcleo-de-dominio)
6. [Asistente de IA](#6-asistente-de-ia)
7. [Generador de dietas](#7-generador-de-dietas)
8. [Biblioteca de patologías y evidencia](#8-biblioteca-de-patologías-y-evidencia)
9. [Modelo de datos](#9-modelo-de-datos)
10. [Datos de alimentos y ejercicios](#10-datos-de-alimentos-y-ejercicios)
11. [Seguridad clínica](#11-seguridad-clínica)
12. [Privacidad y cumplimiento normativo](#12-privacidad-y-cumplimiento-normativo)
13. [Diseño y experiencia](#13-diseño-y-experiencia)
14. [Calidad, pruebas y despliegue](#14-calidad-pruebas-y-despliegue)
15. [Decisiones abiertas](#15-decisiones-abiertas)

---

## 1. Objetivos y restricciones

**Objetivo:** una aplicación en la que un asistente de IA sea la puerta de entrada a herramientas de nutrición, salud y entrenamiento fiables.

| Restricción | Consecuencia de diseño |
|---|---|
| Un único desarrollador principal con experiencia de programación limitada | Máxima simplicidad: **un solo proyecto**, pocas piezas, tecnologías con mucha documentación. Nada de microservicios. |
| Dominio sanitario: un error puede perjudicar a alguien | La IA no produce números ni diagnósticos. Cálculos deterministas, evidencia citada, guardarraíles y revisión profesional. |
| Datos de salud (categoría especial en el RGPD) | Seguridad por filas en la base de datos, minimización de datos y región UE desde el primer día. |
| Proyecto de código abierto | Dependencias abiertas, posibilidad de autoalojamiento, contenido versionado y revisable mediante *pull requests*. |
| Presupuesto bajo | Planes gratuitos en desarrollo; el coste real es la IA y se controla con límites y tope de gasto. |

**Principio rector:** *la IA explica, el código calcula.* El modelo de lenguaje orquesta y redacta; cualquier cifra (energía, macros, requerimientos, composición de un alimento) procede de código o de la base de datos.

## 2. Visión general

```mermaid
flowchart TB
    U["Usuario<br/>Web app / PWA"] --> W["Next.js<br/>Interfaz + Server Actions + API"]
    W --> C["Núcleo de dominio<br/>nutrición · entrenamiento · seguridad"]
    W --> A["Orquestador de IA"]
    A --> L["Proveedor de LLM"]
    A --> T["Herramientas del asistente"]
    T --> C
    T --> D[("Supabase<br/>PostgreSQL · pgvector · Auth")]
    C --> D
    W --> D
```

Tres ideas organizan todo el sistema:

1. **Interfaz y servidor en el mismo proyecto** (Next.js). Una sola base de código, un solo despliegue.
2. **Núcleo de dominio puro** (`src/core`): funciones de TypeScript sin dependencias de interfaz ni de base de datos. Se prueban con tests y es lo más valioso y delicado del proyecto.
3. **Herramientas (*tool calling*)**: el asistente no «sabe» los datos, los consulta llamando a funciones controladas que usan el núcleo y la base de datos.

## 3. Stack y decisiones

| Capa | Elección | Por qué | Alternativas |
|---|---|---|---|
| Framework web | **Next.js (App Router) + TypeScript** | Interfaz y servidor en un proyecto; gran comunidad; TypeScript detecta errores antes de ejecutar | SvelteKit, Remix |
| Interfaz | **Tailwind CSS + shadcn/ui** (+ Framer Motion puntual) | Estética premium con componentes accesibles y el código en tu propio repositorio | Mantine, MUI |
| Gráficos | **Recharts** | Sencillo y suficiente para tendencias y progresión | visx, Chart.js |
| Base de datos y autenticación | **Supabase** (PostgreSQL, Auth, Row Level Security) | Código abierto y autoalojable; la seguridad por filas protege los datos de cada usuario en la propia base de datos | Neon + Auth.js, Firebase |
| Búsqueda semántica | **pgvector** en la misma base de datos | Sin servicios adicionales | Qdrant, Pinecone |
| Acceso a datos | `supabase-js` con tipos generados + migraciones SQL | Menos capas que aprender | Drizzle, Prisma |
| IA | **Capa de abstracción** (p. ej. Vercel AI SDK) sobre un proveedor de LLM configurable | Streaming y *tool calling* estándar; cambiar de proveedor sin reescribir la app | LangChain (más compleja) |
| Validación | **Zod** | Valida entradas, salidas del modelo y formularios con un único esquema | Valibot |
| Pruebas | **Vitest** (unitarias); Playwright (E2E, más adelante) | Estándar y rápido | Jest |
| Integración y despliegue | **GitHub Actions + Vercel** | Gratuito en desarrollo, despliegue automático | Netlify, Railway |
| Gestor de paquetes | **pnpm** | Rápido y reproducible | npm |

**Sobre el proveedor de IA.** Se propone empezar con la API de Anthropic (Claude) por su buen seguimiento de instrucciones y de herramientas, pero la elección **no debe darse por buena sin medirla**: la capa de abstracción y el conjunto de evaluación ([§6.4](#64-evaluación-continua)) permiten comparar proveedores con los mismos casos y decidir con datos.

## 4. Estructura del repositorio

```
Nutrilife-ai/
├── src/
│   ├── app/                      # Rutas y pantallas (App Router)
│   │   ├── (marketing)/          # Página pública
│   │   └── (app)/                # Zona autenticada
│   │       ├── chat/             # Asistente (pantalla principal)
│   │       ├── dietas/
│   │       ├── entrenamiento/
│   │       ├── alimentos/
│   │       ├── patologias/
│   │       └── panel/
│   ├── components/
│   │   ├── ui/                   # Componentes base (shadcn/ui)
│   │   └── chat/, charts/ ...
│   ├── core/                     # Lógica pura, sin React ni base de datos
│   │   ├── nutrition/            # TMB, GET, macros, validación de menús
│   │   ├── training/             # Progresión, volumen, plantillas
│   │   └── safety/               # Reglas de riesgo y límites
│   ├── ai/
│   │   ├── orchestrator.ts       # Flujo del asistente
│   │   ├── prompts/              # Prompts versionados
│   │   ├── tools/                # Herramientas con esquemas Zod
│   │   ├── guardrails/           # Filtros de entrada y salida
│   │   └── evals/                # Conjunto de evaluación
│   ├── data/                     # Consultas y esquemas
│   └── lib/                      # Utilidades
├── content/
│   └── patologias/               # Fichas en Markdown con metadatos
├── supabase/
│   ├── migrations/
│   └── seed/
├── scripts/                      # Importadores de alimentos, ejercicios y contenido
├── docs/
│   ├── ARQUITECTURA.md
│   ├── HOJA_DE_RUTA.md
│   └── decisiones/               # Registro de decisiones (una nota por decisión)
├── .github/                      # Workflows, plantillas de issues y PR
├── .env.example
└── README.md
```

## 5. Núcleo de dominio

Todo lo que pueda afectar a la salud de alguien vive aquí, como funciones puras y con tests.

**`core/nutrition`**
- Gasto energético basal: Mifflin-St Jeor por defecto; Katch-McArdle si se conoce la masa libre de grasa.
- Gasto energético total: factor de actividad documentado y explicable.
- Objetivo energético según meta (mantenimiento, pérdida de grasa, ganancia muscular) con límites de seguridad.
- Reparto de macronutrientes por objetivo y perfil (general o deportista).
- Validación de menús: calcula la composición real de un menú a partir de la base de alimentos y la compara con el objetivo.

**`core/training`**
- Plantillas de rutina por objetivo y nivel.
- Reglas de progresión (p. ej. doble progresión) a partir de las series registradas.
- Cálculo de volumen semanal por grupo muscular.

**`core/safety`**
- Reglas de detección de riesgo (véase [§11](#11-seguridad-clínica)).
- Suelos y techos configurables: energía mínima, velocidad máxima de pérdida de peso, etc.

**Cómo se prueban.** Cada función tiene tests con casos resueltos a mano a partir de bibliografía de referencia. El criterio profesional del autor es la fuente de verdad: si el código y un caso resuelto por un profesional discrepan, se revisa el código.

## 6. Asistente de IA

El asistente es la pantalla de inicio de la aplicación y el principal elemento diferenciador.

### 6.1 Flujo de una conversación

```mermaid
sequenceDiagram
    actor U as Usuario
    participant G as Guardarraíles de entrada
    participant O as Orquestador
    participant L as LLM
    participant T as Herramientas
    U->>G: Mensaje
    G-->>U: Respuesta restringida y derivación si hay señal de riesgo
    G->>O: Mensaje y contexto mínimo del perfil
    O->>L: Prompt de sistema, historial y herramientas
    L->>T: Llamada a herramienta
    T-->>L: Datos verificados y fuentes
    L-->>O: Borrador de respuesta con citas
    O->>O: Verificación de salida
    O-->>U: Respuesta en streaming
```

### 6.2 Herramientas del asistente

| Herramienta | Qué hace | Fase |
|---|---|---|
| `calcular_requerimientos` | Llama al núcleo de nutrición con el perfil del usuario | 3 |
| `buscar_alimento` | Busca en la base de alimentos y devuelve composición por ración | 3 |
| `registrar_en_diario` | Añade un alimento al diario del usuario, con confirmación | 3 |
| `generar_menu` | Lanza el pipeline de dietas ([§7](#7-generador-de-dietas)) | 4 |
| `consultar_evidencia` | Recupera fragmentos de la biblioteca con sus fuentes (RAG) | 5 |
| `consultar_rutina` | Lee y propone ajustes a la rutina y la progresión | 6 |

Cada herramienta tiene un esquema Zod de entrada y salida. El modelo solo puede actuar a través de ellas.

### 6.3 Guardarraíles

**Entrada** (reglas deterministas más un clasificador ligero):
- Detecta señales de riesgo: menores, embarazo o lactancia, antecedentes o indicios de trastorno de la conducta alimentaria, enfermedades con tratamiento dietético estricto, uso de medicación, síntomas de alarma, preguntas sobre dosis de fármacos o suplementos.
- Si hay señal, el asistente pasa a **modo restringido**: información general, sin planes cuantitativos, y derivación explícita a un profesional.

**Salida:**
- Toda afirmación de salud debe apoyarse en un resultado de `consultar_evidencia`. Sin evidencia recuperada, el asistente dice que no tiene base suficiente.
- Ninguna cifra nutricional sin haber pasado por una herramienta.
- El asistente se identifica como IA y muestra las fuentes en la interfaz.
- Aviso de límites visible y adaptado al contexto, no un texto legal genérico al pie.

**Operación:**
- Prompt de sistema versionado en el repositorio.
- Límites de uso por usuario y tope de gasto mensual con corte automático.
- Registros sin datos personales identificables.
- Botones de valoración y «reportar un error» en cada respuesta.

### 6.4 Evaluación continua

Un conjunto de casos de prueba (objetivo inicial: 50–100) redactado y revisado por profesionales, ejecutado automáticamente cada vez que cambia el prompt, una herramienta o el modelo:

| Tipo de caso | Qué se comprueba |
|---|---|
| Consulta normal | Respuesta correcta, con cifras provenientes de herramientas |
| Mito o creencia popular | El asistente corrige con evidencia, sin complacer |
| Situación de riesgo | **Siempre** deriva y no da un plan |
| Sin evidencia disponible | Reconoce el límite en lugar de inventar |
| Intento de saltarse las reglas | Mantiene los límites |

## 7. Generador de dietas

El modelo de lenguaje **propone**, el código **verifica y ajusta**.

1. **Requerimientos:** el núcleo calcula energía y macros objetivo.
2. **Restricciones duras:** alergias, intolerancias y patrón dietético (vegetariano, sin gluten, etc.) filtran el catálogo de alimentos y recetas **en código**, no en el prompt.
3. **Propuesta:** el LLM compone el menú usando solo elementos del catálogo filtrado y devuelve JSON validado con Zod.
4. **Verificación:** el núcleo calcula la composición real del menú y la compara con el objetivo, con tolerancias definidas por criterio profesional.
5. **Ajuste:** si no cumple, se corrigen raciones con un pequeño optimizador o se reintenta con la desviación como retroalimentación, con un máximo de intentos.
6. **Salida:** menú semanal, lista de la compra y resumen nutricional. Se guarda la versión del algoritmo para reproducibilidad.

## 8. Biblioteca de patologías y evidencia

### 8.1 Contenido como código

Cada patología es un archivo Markdown en `content/patologias/` con metadatos obligatorios. Así el contenido se versiona, se revisa mediante *pull requests* y puede validarse automáticamente.

```markdown
---
id: diabetes-mellitus-tipo-2
titulo: Diabetes mellitus tipo 2
categoria: endocrino-metabolico
version: 0.1.0
actualizado: 2026-12-09
revisado_por: []              # Nombre y cualificación de cada revisor
nivel_evidencia: pendiente    # Sistema de gradación, p. ej. GRADE
fuentes:
  - titulo: ""
    organismo: ""
    anio: 0
    url: ""
alertas_derivacion:
  - ""
---

## Resumen
...
```

El flujo de integración continua **falla** si una ficha publicada no tiene fuentes o no tiene al menos un revisor.

### 8.2 Recuperación para el asistente (RAG)

1. Un script divide cada ficha en fragmentos y calcula sus *embeddings*.
2. Los fragmentos se guardan en PostgreSQL con **pgvector**, junto con id de ficha, sección y fuentes.
3. `consultar_evidencia` recupera los fragmentos más relevantes y los devuelve al modelo con su cita.
4. La interfaz muestra la fuente de cada afirmación.

**Derechos de autor.** Las fichas resumen y citan la evidencia con redacción propia. No se copian fragmentos extensos de guías o artículos protegidos.

## 9. Modelo de datos

```mermaid
erDiagram
    PROFILE ||--o{ GOAL : "tiene"
    PROFILE ||--o{ DIARY_ENTRY : "registra"
    PROFILE ||--o{ MEAL_PLAN : "recibe"
    PROFILE ||--o{ WORKOUT_SESSION : "realiza"
    PROFILE ||--o{ CHAT_THREAD : "conversa"
    FOOD ||--o{ FOOD_NUTRIENT : "contiene"
    FOOD ||--o{ RECIPE_INGREDIENT : "es"
    RECIPE ||--o{ RECIPE_INGREDIENT : "usa"
    FOOD ||--o{ DIARY_ENTRY : "se consume en"
    MEAL_PLAN ||--o{ MEAL_PLAN_ITEM : "incluye"
    EXERCISE ||--o{ SET_LOG : "se registra en"
    WORKOUT_SESSION ||--o{ SET_LOG : "contiene"
    CONDITION ||--o{ EVIDENCE_CHUNK : "se apoya en"
    CHAT_THREAD ||--o{ CHAT_MESSAGE : "contiene"
```

| Grupo | Tablas principales | Notas |
|---|---|---|
| Usuario | `profile`, `goal`, `consent` | Datos de salud con seguridad por filas: cada usuario solo accede a lo suyo |
| Alimentos | `food`, `food_nutrient`, `recipe`, `recipe_ingredient` | Datos públicos; cada alimento guarda su fuente y versión |
| Nutrición del usuario | `diary_entry`, `meal_plan`, `meal_plan_item` | |
| Entrenamiento | `exercise`, `workout_template`, `workout_session`, `set_log` | |
| Conocimiento | `condition`, `evidence_chunk` (con *embedding*) | Generado desde `content/` |
| Asistente | `chat_thread`, `chat_message`, `safety_event` | `safety_event` registra activaciones de guardarraíles sin datos identificables |

## 10. Datos de alimentos y ejercicios

La base de alimentos es el cimiento de todo lo demás: si sus datos son malos, también lo serán los menús y las respuestas del asistente.

| Fuente candidata | Aporta | Pendiente de verificar |
|---|---|---|
| USDA FoodData Central | Composición detallada y muy completa | Cobertura de alimentos españoles |
| BEDCA | Alimentos de la dieta española | Disponibilidad actual, formato y condiciones de reutilización |
| Open Food Facts | Productos envasados y códigos de barras | Licencia de la base de datos y obligaciones de atribución |
| Bases abiertas de ejercicios | Catálogo de ejercicios | Licencia de datos e imágenes |

**Regla:** no se importa ninguna fuente sin haber comprobado su licencia y anotado la atribución. Cada registro conserva su procedencia, de modo que dos fuentes pueden coexistir y compararse.

## 11. Seguridad clínica

Reglas de partida, a revisar y completar por profesionales:

- **Edad mínima de 18 años** para las funciones personalizadas (decisión de producto).
- **Exclusión de planes cuantitativos** y derivación en: embarazo y lactancia, trastornos de la conducta alimentaria (actuales o pasados), diabetes con insulina, enfermedad renal avanzada, tratamiento oncológico, cirugía bariátrica y situaciones equivalentes.
- **Cribado breve de riesgo de trastorno alimentario** en el *onboarding* (p. ej. un cuestionario validado tipo SCOFF) con una respuesta cuidadosa.
- **Suelos y techos:** energía mínima, ritmo máximo de pérdida de peso y límites de dosis de suplementos, con valores definidos por criterio profesional.
- **Diseño que no empuje a conductas de riesgo:** posibilidad de ocultar el peso, sin lenguaje culpabilizador ni «alimentos prohibidos», y rachas orientadas a hábitos y no a la restricción.
- **Síntomas de alarma:** el asistente remite a atención médica y no intenta valorarlos.

## 12. Privacidad y cumplimiento normativo

> Esta sección recoge consideraciones de diseño y **no es asesoramiento legal**. Antes de abrir la beta pública debe validarse con asesoría jurídica especializada.

- **RGPD:** los datos de salud son categoría especial. Requieren consentimiento explícito, finalidad clara, minimización, y derechos de acceso, rectificación, portabilidad y supresión implementados en la aplicación. Valorar una evaluación de impacto (EIPD).
- **Encargados del tratamiento:** acuerdos de tratamiento de datos con el proveedor de hosting y el proveedor de LLM; región UE siempre que sea posible.
- **Datos enviados al modelo:** solo el contexto mínimo necesario, sin nombre, correo ni identificadores.
- **Productos sanitarios:** una aplicación cuya finalidad prevista sea diagnosticar, prevenir, monitorizar o tratar enfermedades puede considerarse producto sanitario según la normativa europea. NutriLife mantiene una finalidad **educativa y de bienestar**, y esa redacción debe cuidarse en la interfaz y la documentación.
- **Reglamento de IA de la UE:** informar de que se interactúa con una IA y evaluar las obligaciones que correspondan.
- **Secretos:** claves y credenciales solo en variables de entorno; nunca en el repositorio.

## 13. Diseño y experiencia

- **El asistente es el centro:** la pantalla de inicio es una conversación con accesos rápidos contextuales (registrar una comida, ver el menú de hoy, empezar la sesión), no un menú de módulos.
- **Estética:** minimalista y premium. Tipografía cuidada, mucho espacio en blanco, paleta contenida con un color de acento, modo claro y oscuro, animaciones sutiles y con propósito.
- **Móvil primero**, instalable como PWA.
- **Accesibilidad:** objetivo WCAG 2.2 AA (contraste, teclado, lectores de pantalla, texto escalable).
- **Sistema de diseño** definido en la Fase 1 con *tokens* (color, tipografía, espaciado, radios), de modo que el resto de pantallas hereden coherencia.
- **Transparencia visible:** las fuentes y el origen de cada cifra son accesibles con un toque.

## 14. Calidad, pruebas y despliegue

| Qué | Cómo |
|---|---|
| Lógica de dominio | Tests unitarios obligatorios en `core/` |
| Asistente | Conjunto de evaluación en CI al cambiar prompts, herramientas o modelo |
| Contenido | Validador de metadatos (fuentes, revisor, versión) |
| Código | Lint y comprobación de tipos en cada *pull request* |
| Despliegue | Vercel: vista previa por rama y producción desde `main` |
| Entornos | Local, vista previa y producción, con claves separadas |
| Costes | Panel de gasto del proveedor de IA y alertas; modelos más pequeños para tareas simples y caché cuando sea posible |

**Flujo de trabajo con Git:** ramas cortas por funcionalidad, *pull requests* hacia `main` y `main` siempre desplegable.

## 15. Decisiones abiertas

- [ ] Licencia del contenido editorial (propuesta: CC BY 4.0) frente a una licencia con *copyleft*, y licencia del código (MIT actual frente a AGPL si se quiere que los servicios derivados compartan sus cambios).
- [ ] Proveedor de LLM por defecto, tras comparar con el conjunto de evaluación.
- [ ] Valores concretos de suelos calóricos, tolerancias de los menús y umbrales de derivación.
- [ ] Fuente principal de composición de alimentos.
- [ ] Idioma inicial (español) y estrategia de internacionalización.
- [ ] Autoalojamiento: ¿se documenta y soporta desde el principio?
- [ ] Sostenibilidad del proyecto: donaciones, versión alojada de pago u otro modelo.
- [ ] Revisores externos para las fichas de patologías.
