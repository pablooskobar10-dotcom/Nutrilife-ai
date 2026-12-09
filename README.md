[README.md](https://github.com/user-attachments/files/36088699/README.md)
<div align="center">

# 🌿 NutriLife

### Nutrición, salud y entrenamiento con una IA que cita sus fuentes

Aplicación de código abierto que acerca el conocimiento científico sobre nutrición y salud a la población general y a deportistas, sin sustituir el asesoramiento de los profesionales sanitarios.

![Licencia: MIT](https://img.shields.io/badge/licencia-MIT-green.svg)
![Estado: en desarrollo](https://img.shields.io/badge/estado-en%20desarrollo-orange.svg)
![Fase 0: preparación](https://img.shields.io/badge/fase-0%20%C2%B7%20preparaci%C3%B3n-blue.svg)
![PRs bienvenidas](https://img.shields.io/badge/PRs-bienvenidas-brightgreen.svg)

[Visión](#visión) · [Funcionalidades](#funcionalidades) · [Arquitectura](docs/ARQUITECTURA.md) · [Hoja de ruta](docs/HOJA_DE_RUTA.md) · [Contribuir](#cómo-contribuir)

</div>

---

> ⚠️ **Aviso importante.** NutriLife es una herramienta educativa y de apoyo al bienestar. **No diagnostica, no trata y no sustituye el consejo de médicos, dietistas-nutricionistas ni farmacéuticos.** Si tienes una enfermedad, tomas medicación, estás embarazada o en periodo de lactancia, eres menor de edad o has tenido un trastorno de la conducta alimentaria, consulta con un profesional antes de cambiar tu alimentación o tu actividad física.

## Visión

La información fiable sobre nutrición y rendimiento deportivo existe, pero está dispersa en guías clínicas y artículos científicos, y convive con una enorme cantidad de mitos y de consejos sin base. NutriLife quiere cerrar esa brecha: traducir la evidencia científica en herramientas prácticas, claras y accesibles.

El proyecto nace desde la formación en Farmacia y Nutrición Humana y Dietética, y se apoya en una idea central: **la inteligencia artificial es la interfaz, pero la ciencia es la base**. El asistente conversa, explica y orienta; los cálculos los hace código verificado y las recomendaciones de salud salen de fuentes citadas y revisadas.

## Funcionalidades

| | Funcionalidad | Qué ofrece | Fase |
|---|---|---|---|
| 🤖 | **Asistente de IA** | Conversación en lenguaje natural sobre nutrición y rendimiento deportivo. Consulta datos reales (alimentos, cálculos, evidencia) y cita sus fuentes. Es el eje de la aplicación. | 3 |
| 🍽️ | **Dietas y menús personalizados** | Menús según objetivo, preferencias, alergias e intolerancias, con macros verificados contra la base de alimentos y lista de la compra. | 4 |
| 🩺 | **Biblioteca de patologías** | Fichas con recomendaciones nutricionales basadas en evidencia, fuentes citadas, nivel de evidencia y señales de alarma. | 5 |
| 🏋️ | **Guía de entrenamiento** | Catálogo de ejercicios, rutinas y registro de series con seguimiento de la progresión. | 6 |
| 🥑 | **Alimentos y recetas** | Base de datos de composición nutricional, raciones y recetas. | 2 |
| 📈 | **Panel de seguimiento** | Objetivos, hábitos, medidas y tendencias en un único panel. | 2 y 7 |

## Principios de diseño

1. **La IA explica, el código calcula.** Calorías, macronutrientes y requerimientos los produce un motor determinista y probado con tests. El modelo de lenguaje nunca es la fuente de los números.
2. **Evidencia citada.** Toda afirmación de salud enlaza a su fuente. Si no hay base suficiente, el asistente lo dice.
3. **Seguridad primero.** La aplicación detecta situaciones de riesgo (embarazo, menores, trastornos de la conducta alimentaria, medicación, síntomas de alarma) y deriva a un profesional en lugar de dar un plan.
4. **Privacidad por diseño.** Los datos de salud son especialmente sensibles: se recoge solo lo necesario, con consentimiento explícito y control total del usuario sobre ellos.
5. **Abierto y auditable.** Código y contenido son públicos: cualquiera puede revisar cómo funciona y proponer mejoras.
6. **Diseño sobrio y accesible.** Estética minimalista y premium, pensada primero para móvil y con criterios de accesibilidad.

## Estado del proyecto

🚧 **Fase 0 · Preparación.** Por ahora el repositorio contiene la documentación de diseño. Todavía no hay una versión utilizable. Puedes seguir el avance en la [hoja de ruta](docs/HOJA_DE_RUTA.md).

## Tecnología

| Capa | Elección |
|---|---|
| Aplicación web | [Next.js](https://nextjs.org/) + TypeScript (PWA instalable en móvil) |
| Interfaz | Tailwind CSS + shadcn/ui |
| Base de datos y autenticación | [Supabase](https://supabase.com/) (PostgreSQL, Auth, seguridad por filas, pgvector) |
| Inteligencia artificial | Capa de abstracción sobre un proveedor de LLM configurable, con *tool calling* y recuperación de evidencia (RAG) |
| Calidad | Vitest, GitHub Actions, conjunto de evaluación del asistente |
| Despliegue | Vercel + Supabase en región de la UE |

Las decisiones, sus alternativas y su justificación están en [docs/ARQUITECTURA.md](docs/ARQUITECTURA.md).

## Estructura del repositorio (prevista)

```
Nutrilife-ai/
├── src/
│   ├── app/          # Pantallas y rutas
│   ├── components/   # Componentes de interfaz
│   ├── core/         # Lógica pura: nutrición, entrenamiento, seguridad
│   ├── ai/           # Orquestador del asistente, prompts, herramientas, evaluaciones
│   └── data/         # Acceso a la base de datos
├── content/          # Biblioteca de patologías (Markdown revisado por profesionales)
├── supabase/         # Migraciones y datos iniciales
├── scripts/          # Importación de bases de datos de alimentos y ejercicios
└── docs/             # Arquitectura, hoja de ruta y decisiones
```

## Primeros pasos

> Esta sección se completará al terminar la Fase 0. El flujo previsto es:

```bash
git clone https://github.com/pablooskobar10-dotcom/Nutrilife-ai.git
cd Nutrilife-ai
pnpm install
cp .env.example .env.local   # añade tus claves; este archivo nunca se sube a GitHub
pnpm dev
```

## Hoja de ruta

| Versión | Contenido |
|---|---|
| **v0.1** · alfa privada | Perfil, cálculo de requerimientos, base de alimentos, diario y asistente de IA |
| **v0.2** | Generador de dietas y menús |
| **v0.3** | Biblioteca de patologías con evidencia citada |
| **v0.4** | Guía de entrenamiento y progresión |
| **v0.5** | Panel de seguimiento y hábitos |
| **v0.9** · beta pública | Pruebas con usuarios, accesibilidad, privacidad e internacionalización |
| **v1.0** | Primera versión estable |

Detalle completo, entregables y criterios de cada fase en [docs/HOJA_DE_RUTA.md](docs/HOJA_DE_RUTA.md).

## Cómo contribuir

NutriLife necesita perfiles muy distintos, no solo programadores:

- 💻 **Desarrollo:** interfaz, backend, IA, tests.
- 🩺 **Profesionales sanitarios** (dietistas-nutricionistas, farmacéuticos, médicos, graduados en ciencias del deporte): revisión de contenido y de las reglas de seguridad.
- 🎨 **Diseño y UX:** sistema de diseño, accesibilidad, microinteracciones.
- 🌍 **Traducción y divulgación.**

La guía de contribución (`CONTRIBUTING.md`) llegará con la Fase 0. Mientras tanto, puedes abrir un *issue* con ideas, dudas o correcciones.

## Seguridad, privacidad y ética

- Los datos de salud se tratan como categoría especial (RGPD): consentimiento explícito, minimización, derecho de acceso, portabilidad y supresión.
- Ninguna clave ni dato personal se incluye en el repositorio.
- El asistente declara que es una IA, muestra sus fuentes y deriva a profesionales ante señales de riesgo.
- Si encuentras una vulnerabilidad o un error de contenido que pueda perjudicar a alguien, escríbelo en un *issue* marcado como `seguridad` o contacta con la autoría.

## Fuentes de datos y evidencia (previstas)

La licencia y las condiciones de uso de cada fuente se verificarán antes de integrarla, y se atribuirán en la aplicación.

- **Alimentos:** USDA FoodData Central, Open Food Facts, BEDCA (base de datos española de composición de alimentos).
- **Ejercicios:** bases de datos abiertas de ejercicios.
- **Evidencia:** guías y posicionamientos de organismos como EFSA, OMS, AESAN, ESPEN, ISSN o ACSM, y sociedades científicas de cada especialidad.

## Licencia

El código se distribuye bajo la licencia [MIT](LICENSE). El contenido editorial (biblioteca de patologías) se publicará bajo una licencia abierta de contenidos, con propuesta de CC BY 4.0.

## Autoría

Creado por [@pablooskobar10-dotcom](https://github.com/pablooskobar10-dotcom), estudiante del Doble Grado en Farmacia y Nutrición Humana y Dietética.
