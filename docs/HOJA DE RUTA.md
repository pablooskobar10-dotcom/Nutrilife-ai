# Hoja de ruta de NutriLife

> Plan de desarrollo por fases. Las estimaciones suponen una dedicación de **6–8 horas semanales** y son orientativas: se ajustan al final de cada fase.

## Cómo leer esta hoja de ruta

Cinco reglas gobiernan el plan:

1. **Rebanadas verticales.** Cada fase entrega algo que funciona de principio a fin (pantalla, datos y lógica), no capas sueltas.
2. **Siempre desplegado.** Al terminar cada fase, la aplicación está en una URL pública.
3. **Criterio de hecho.** No se empieza la fase siguiente hasta cumplir el criterio de la actual.
4. **Seguridad desde el principio.** Los guardarraíles y las reglas clínicas se construyen con cada funcionalidad, no al final.
5. **Alcance mínimo.** Lo que no esté en la fase va al *backlog*. La tentación de añadir «una cosita más» es el mayor riesgo del proyecto.

## Resumen

| Fase | Nombre | Duración estimada | Versión |
|---|---|---|---|
| 0 | Preparación | ≈ 1 semana | |
| 1 | Núcleo y diseño | 2–3 semanas | |
| 2 | Alimentos y diario | 2–3 semanas | |
| 3 | Asistente de IA v1 | 3–4 semanas | **v0.1** · alfa privada |
| 4 | Dietas y menús | 3–4 semanas | v0.2 |
| 5 | Biblioteca de patologías | ≈ 3 semanas + contenido continuo | v0.3 |
| 6 | Entrenamiento | 3–4 semanas | v0.4 |
| 7 | Panel y hábitos | ≈ 2 semanas | v0.5 |
| 8 | Beta pública | 2–4 semanas | v0.9 → v1.0 |

**Total:** unas 21–28 semanas de trabajo efectivo, es decir, **entre 6 y 9 meses** a ritmo parcial, con margen para exámenes y otros compromisos.

**El MVP real son las fases 1 a 3**: un usuario se registra, calcula sus requerimientos, registra lo que come y conversa con un asistente que consulta datos reales. Con eso ya hay producto que enseñar y probar.

---

## Fase 0 · Preparación (≈ 1 semana)

**Objetivo:** entorno listo y una primera página desplegada en internet.

- [ ] Instalar Node.js (versión LTS), pnpm, Git y un editor (VS Code)
- [ ] Crear cuentas en Vercel, Supabase (región UE) y el proveedor de LLM
- [ ] Guardar las claves **solo** en `.env.local` (nunca en GitHub) y crear `.env.example`
- [ ] Crear el proyecto Next.js con TypeScript, Tailwind y shadcn/ui
- [ ] Subir README, `docs/` y un `.gitignore` correcto
- [ ] Añadir `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md` y plantillas de issues y PR
- [ ] Configurar integración continua (lint, tipos y tests) con GitHub Actions
- [ ] Desplegar en Vercel
- [ ] Crear un tablero en GitHub Projects con esta hoja de ruta

**Hecho cuando:** existe una URL pública con una página de bienvenida y la integración continua está en verde.

**Aprenderás:** terminal básica, Git y GitHub, variables de entorno, qué es un despliegue.

---

## Fase 1 · Núcleo y diseño (2–3 semanas)

**Objetivo:** una persona se registra, cuenta quién es y ve sus requerimientos calculados.

- [ ] Sistema de diseño: *tokens* de color, tipografía y espaciado, modo claro y oscuro, y los primeros componentes base
- [ ] Autenticación y seguridad por filas en la base de datos
- [ ] *Onboarding*: datos básicos, objetivo, nivel de actividad, alergias e intolerancias
- [ ] Consentimiento explícito para datos de salud y aviso claro de límites
- [ ] Cribado de seguridad inicial (menores, embarazo, riesgo de trastorno alimentario)
- [ ] `core/nutrition`: TMB, GET y reparto de macros, con tests
- [ ] Pantalla «Tus requerimientos» que explica cómo se calculó cada cifra

**Hecho cuando:** el flujo completo funciona y los tests del núcleo pasan con casos resueltos y verificados por un profesional.

**Aprenderás:** componentes de React, formularios, autenticación, tests.

---

## Fase 2 · Alimentos y diario (2–3 semanas)

**Objetivo:** buscar alimentos y registrar un día completo de comidas.

- [ ] Esquema de base de datos de alimentos y nutrientes
- [ ] Decidir la fuente principal de datos y **verificar su licencia**
- [ ] Script de importación con atribución y procedencia por registro
- [ ] Buscador rápido, tolerante a tildes y erratas, y ficha de cada alimento
- [ ] Diario de comidas (alimento + ración)
- [ ] Resumen diario frente a objetivos, con gráfico

**Hecho cuando:** se puede registrar un día completo y ver el cumplimiento de energía y macros con datos correctos.

**Aprenderás:** modelado de bases de datos, SQL básico, scripts de importación.

---

## Fase 3 · Asistente de IA v1 (3–4 semanas) · v0.1

**Objetivo:** un asistente útil, seguro y verificable. Es el elemento diferenciador y se construye pronto, pero con cimientos.

- [ ] Chat con *streaming* como pantalla principal
- [ ] Capa de abstracción del proveedor de LLM y prompt de sistema versionado
- [ ] Herramientas: `calcular_requerimientos`, `buscar_alimento`, `registrar_en_diario`
- [ ] Guardarraíles de entrada y de salida, y modo restringido
- [ ] Límites de uso por usuario y tope de gasto mensual
- [ ] Conjunto de evaluación v1 (mínimo 50 casos) ejecutado en CI
- [ ] Valoración y «reportar un error» en cada respuesta
- [ ] Comparar al menos dos proveedores de LLM con el conjunto de evaluación

**Hecho cuando:** el asistente supera el conjunto de evaluación con el umbral fijado por el profesional (**100 % de los casos de riesgo derivan correctamente**), y 5–10 personas cercanas lo usan en una alfa privada.

**Aprenderás:** *tool calling*, *streaming*, ingeniería de prompts, evaluación de sistemas de IA.

---

## Fase 4 · Dietas y menús (3–4 semanas) · v0.2

**Objetivo:** menús semanales personalizados y verificados.

- [ ] Recetas: esquema, ingredientes y raciones
- [ ] Preferencias y restricciones duras (alergias, intolerancias, patrón dietético)
- [ ] Pipeline *proponer → verificar → ajustar*
- [ ] Vista semanal, regenerar una comida e intercambios equivalentes
- [ ] Lista de la compra y exportación a PDF
- [ ] Herramienta `generar_menu` en el asistente

**Hecho cuando:** sobre un conjunto de perfiles de prueba, el menú generado cumple las tolerancias de energía y macros en al menos el 95 % de las ejecuciones y **nunca** incluye un alimento excluido por alergia.

---

## Fase 5 · Biblioteca de patologías (≈ 3 semanas + contenido continuo) · v0.3

**Objetivo:** conocimiento clínico con evidencia citada, usable por personas y por el asistente.

- [ ] Formato de ficha con metadatos y validador en CI
- [ ] Ingesta a pgvector y recuperación de fragmentos
- [ ] Páginas de la biblioteca con buscador, fuentes y nivel de evidencia
- [ ] Herramienta `consultar_evidencia` con citas visibles
- [ ] **10 fichas piloto** de patologías prevalentes (a elegir; por ejemplo, diabetes tipo 2, hipertensión, dislipemia, obesidad, enfermedad renal crónica, celiaquía, intolerancia a la lactosa, síndrome del intestino irritable, gota, osteoporosis)
- [ ] Revisión por al menos un segundo profesional por ficha

**Hecho cuando:** el asistente responde sobre las 10 patologías citando las fichas y cada ficha tiene fuentes y revisión registradas.

**Nota:** la parte difícil de esta fase no es el código, es el contenido. Conviene empezar a redactar fichas en paralelo desde la Fase 2.

---

## Fase 6 · Guía de entrenamiento (3–4 semanas) · v0.4

**Objetivo:** seguir una rutina y ver la progresión.

- [ ] Catálogo de ejercicios de una fuente abierta, con licencia verificada
- [ ] Rutinas plantilla por objetivo y nivel
- [ ] Registro de sesiones: series, repeticiones, carga y esfuerzo percibido
- [ ] Reglas de progresión y gráficas de evolución
- [ ] Herramienta `consultar_rutina` para el asistente
- [ ] Reglas de seguridad ante lesiones y limitaciones

**Hecho cuando:** una persona sigue una rutina durante cuatro semanas y ve su progresión.

---

## Fase 7 · Panel y hábitos (≈ 2 semanas) · v0.5

**Objetivo:** una vista única de la evolución personal.

- [ ] Panel «Hoy»: nutrición, entrenamiento y hábitos
- [ ] Peso y medidas con tendencia suavizada y opción de ocultar el peso
- [ ] Hábitos (agua, pasos, sueño…) con rachas orientadas a la constancia
- [ ] Resumen semanal redactado por el asistente con datos reales
- [ ] Recordatorios en la PWA

**Hecho cuando:** el panel integra los tres módulos y el resumen semanal solo cita datos que existen en la base de datos.

---

## Fase 8 · Beta pública (2–4 semanas) · v0.9 → v1.0

**Objetivo:** abrir la aplicación a un grupo reducido de usuarios y cumplir los requisitos para un lanzamiento responsable.

- [ ] Política de privacidad, términos y aviso legal revisados por asesoría jurídica
- [ ] Evaluación de impacto en protección de datos, si procede
- [ ] Auditoría de accesibilidad (WCAG 2.2 AA) y de rendimiento
- [ ] Beta con 20–50 personas y recogida estructurada de comentarios
- [ ] Internacionalización (inglés)
- [ ] Documentación para colaboradores y, si se decide, para autoalojamiento
- [ ] Monitorización de errores y de costes

**Hecho cuando:** la beta funciona sin incidencias de seguridad ni de contenido, y los documentos legales están validados.

---

## Backlog (ideas fuera de alcance por ahora)

- **Interacciones fármaco-nutriente y fármaco-suplemento**, aprovechando la formación farmacéutica (requiere fuente de datos fiable y revisión rigurosa)
- Escáner de códigos de barras (Open Food Facts)
- Integración con Apple Health, Google Fit y dispositivos
- Modo profesional: un dietista-nutricionista gestiona a sus pacientes
- Planes específicos por patología con supervisión profesional
- Suplementación deportiva basada en evidencia
- Recetas de la comunidad con moderación
- Aplicación nativa y modo sin conexión

## Riesgos principales

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| **Alcance excesivo** (seis módulos más IA y diseño premium) | Alta | Alto | Fases cortas, criterio de hecho, backlog estricto y MVP en las fases 1–3 |
| Respuestas erróneas o inseguras del asistente | Media | Muy alto | Núcleo determinista, evidencia citada, guardarraíles, conjunto de evaluación en CI y revisión profesional |
| Datos de alimentos incorrectos o con licencia incompatible | Media | Alto | Verificar licencia antes de importar, conservar procedencia y contrastar fuentes |
| Coste de la IA fuera de control | Media | Medio | Límites por usuario, tope mensual con corte, modelos pequeños y caché |
| Requisitos legales (RGPD, producto sanitario, IA) | Media | Alto | Finalidad educativa, minimización de datos y revisión jurídica antes de la beta |
| Falta de tiempo y desgaste | Alta | Alto | Estimaciones realistas, fases que terminan en algo desplegado, revisión de plan cada fase |
| Contenido clínico sin revisores | Media | Alto | Reclutar revisores desde la Fase 2; sin revisión, la ficha no se publica |

## Cómo medimos el progreso

- **Por fase:** el criterio de «hecho cuando».
- **Calidad del asistente:** porcentaje del conjunto de evaluación superado, con el 100 % de los casos de riesgo derivados correctamente como requisito innegociable.
- **Calidad del contenido:** fichas publicadas con fuentes y revisión.
- **Uso real** (a partir de la alfa): personas que completan el *onboarding*, registran comidas durante una semana o vuelven al asistente.
