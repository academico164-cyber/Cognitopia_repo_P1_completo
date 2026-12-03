# Cognitopia · Jobs that Protect Life · Término 1

Repositorio completo del proyecto Discovery Lab **Jobs that Protect Life** (3.°, 13 semanas, ABP) con sus tres áreas: Math (Milo · Number Nest), Science (Tinea · Lantern Woods) y ESL (Rowan · Wordwind Peaks). Todo funciona sin conexión: no hay formularios, ni envío de datos, ni analítica. El progreso se guarda solo en el navegador de cada estudiante.

Versión recopilada el 1 de diciembre de 2026 a partir de las versiones finales de cada parte, la ficha de proyecto ajustada (xlsx) y los controles de cambios del 30 de noviembre y del 1 de diciembre.

## Cómo se entra

- `index.html`: portada con todos los enlaces y el mapa semana a semana.
- `cognitopia.html`: el mundo 3D navegable. Desde el Mission Center, las tres aulas (Math Hall, Mutis Library, ESL Hall) y los tableros de cada aula se llega a todas las páginas.
- Todas las páginas tienen un botón **Cognitopia** abajo a la izquierda para volver al mundo.

## Estructura (31 HTML + este README)

| Parte | Página de generalidades | Estaciones o fases |
|---|---|---|
| Proyecto | `jobs_that_protect_life.html` | `jtpl_phase1_problem_question.html` · `jtpl_phase2_plan.html` · `jtpl_phase3_research.html` · `jtpl_phase4_create.html` · `jtpl_phase5_present.html` · `jtpl_phase6_evaluate_reflect.html` |
| Math · Number Nest | `number_nest.html` (+ `number_nest_presentation.html`) | `nn1_value_village.html` · `nn2_regroup_ridge.html` · `nn2b_take_away_trail.html` · `nn3_chance_creek.html` · `nn4_graph_grove.html` · recursos flexibles `vv_nivelacion.html` y `vv_enriquecimiento.html` |
| Science · Lantern Woods | `lantern_woods.html` | `lw1_root_rock_glade.html` · `lw2_weather_meadow.html` · `lw3_lookout_hill.html` · `lw4_web_woods.html` · `lw5_lantern_pond.html` |
| ESL · Wordwind Peaks | `wordwind_peaks.html` | `wp1_job_junction.html` · `wp2_helper_home.html` · `wp3_story_stream.html` · `wp4_market_of_many.html` · `wp5_writers_roost.html` · `wp6_echo_summit.html` |
| Mundo | `cognitopia.html` | `index.html` |

## Mapa de coherencia (semana → fase → misiones → estación de cada área)

La semana 1 es de inducción y la 13 es Spirit week (sin actividades de proyecto).

| Semana | Fase del proyecto | Misiones | Math | Science | ESL |
|---|---|---|---|---|---|
| 2 | 1 · Problem question and SDGs | 0, 1, 2 | Value Village | Ecosystem Detectives | Job Junction |
| 3 | 1 · Problem question and SDGs | 3, 4 | Value Village | Ecosystem Detectives | Job Junction |
| 4 | 2 · Plan | 5, 6 | Regroup Ridge | The Survival Lab | Helper Home |
| 5 | 3 · Research | 7, 8 | Take-Away Trail | Ecosystem Mapping Mission | Story Stream |
| 6 | 3 · Research | 9, 10, 11 | Take-Away Trail + Chance Creek como herramienta (misión 11) | The Interaction Investigators | Market of Many |
| 7 | 3 · Research | 12 | Take-Away Trail + Graph Grove como herramienta (misión 12) | The Interaction Investigators | Market of Many |
| 8 | 4 · Create | 13 | Chance Creek | Ecosystem Engineers | Writer's Roost |
| 9 | 4 · Create | 14, 15 | Chance Creek | Ecosystem Engineers | Writer's Roost |
| 10 | 4 · Create | 16 | Chance Creek | Ecosystem Engineers | Writer's Roost |
| 11 | 5 · Present | 17, 18 | Graph Grove | Ecosystem Engineers | Echo Summit |
| 12 | 5 · Present + 6 · Evaluate and reflect | 19, 20, 21, 22 | Graph Grove | Ecosystem Engineers | Echo Summit |

Cada misión del proyecto tiene la franja **"Learn more with the explorers"** con el enlace a la estación de cada área de esa semana, y cada estación de Math enlaza de vuelta a sus misiones del proyecto. Los enlaces del tipo `jobs_that_protect_life.html#aN` abren solos la fase correcta.

## Qué se ajustó en esta recopilación

**Proyecto (7 HTML).** Se tomó la versión del repositorio del proyecto (página principal + 6 fases), que ya tenía aplicados los dos controles de cambios. Se revisaron punto por punto contra los Word del 30 nov. y del 1 dic. Además:
- La misión 1 abre directamente Number Nest, Lantern Woods y Wordwind Peaks (antes decía "Your teacher will share the link" y Number Nest apuntaba al repositorio viejo).
- Cada misión (1 a 22) enlaza la estación de Math, Science y ESL de su semana.

**Math · Number Nest.**
- Fase "Launch" cambiada por "Problem question and SDGs" y semanas 1–3 por 2–3 (la semana 1 es inducción).
- La página general y la presentación tenían el proyecto viejo (luz y sonido, barrera de sombra o sonido, modelo de hábitat). Ahora muestran la ruta, los productos y la feria de la ficha: triorama, Job flyer individual hecho a mano, instructivo, encuesta con gráfico, presentación en Canva y propuesta de cuidado.
- Los recuadros "Go to the project" y "Explore with my friends" de las 5 estaciones apuntaban a actividades viejas (Fair test, Shadow Hollow, Echo Canyon, Quiet Grove). Ahora enlazan las misiones actuales y las estaciones de Tinea y Rowan de las mismas semanas.
- Roles del equipo: Reporter, Recorder, Timekeeper, Coordinator.
- Chance Creek (semanas 8–10) y Graph Grove (semanas 11–12) conservan sus semanas, como están en el AVA. Se indica que se usan como herramienta en las semanas 6 y 7 (misiones 11 y 12).

**Science · Lantern Woods.** Se quitaron las páginas de redirección viejas (`lw3_web_woods`, `lw4_lantern_pond`). Se cambió "care action" por "caring action" y, en la estación 1, las semanas 1–3 por 2–3 y "Driving question" por "Problem question and SDGs".

**ESL · Wordwind Peaks.** Las 6 celdas del plan semanal que no coincidían con la ficha (semanas 2, 3 y 6) ahora tienen el texto de la ficha. Los roles se mantienen como los cambió el proyecto.

**Cognitopia.** Se actualizó la lista completa de páginas: 5 estaciones de Science, 6 de ESL, la presentación y los recursos flexibles de Math, y las 6 fases. Las fases y semanas abren directamente la página de cada fase. También se actualizaron los pasos de Tinea y Rowan con las estaciones nuevas, los tableros de la biblioteca (6) y del ESL Hall (7), el Tech Lab (investigación en la misión 10 y Canva en la misión 16) y el seguimiento del progreso de cada área.

## Cambios del 3 de diciembre de 2026

- **Job flyer físico e individual** (misión 14): cada estudiante lo hace a mano, en papel, y el equipo los pega en la bitácora. El ejemplo ahora es el flyer de Rowan (Park Ranger, de Writer's Roost). En Technology, la semana 9 pasa a ser fotografiar los flyers para la presentación en Canva, con créditos.
- **Misión 16:** imágenes del guion de Rowan (las 6 partes y el ejemplo Job Fair).
- **Fase 5:** pregunta guía con "present" en lugar de "convince", descripción con los productos (como en la fase 4), "What we do" con bitácora, triorama, flyers y Canva, y el guion de Rowan en la misión 17.
- **Fase 6:** una sola autoevaluación (misión 20, parte 2) con columnas Not yet, A little, Well y Very well, caritas para escoger y botón para imprimirla en una hoja. Incluye los temas de ESL (jobs and professions, presente simple, frequency adverbs, modal verbs, linking words) y los de Math, Science, Technology y equipo. La misión 21 ya no repite la autoevaluación: usa esas mismas respuestas para mostrar fortalezas y metas.

## Publicar en GitHub Pages

1. Crea un repositorio (por ejemplo `cognitopia`) en la cuenta academico164-cyber.
2. Add file → Upload files → arrastra los 32 archivos (no la carpeta) → Commit changes.
3. Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.
4. La dirección queda como `https://academico164-cyber.github.io/cognitopia/` (portada) y cada página cuelga de ahí, por ejemplo `.../cognitopia/nn1_value_village.html`.
5. No cambies los nombres de los archivos: todas las páginas se enlazan entre sí con esos nombres.

## Seguridad

- Sin `fetch`, `XMLHttpRequest`, formularios ni analítica en las páginas. En `cognitopia.html`, la librería three.js incluida trae cargadores de archivos que el mundo nunca usa: todo se dibuja con código.
- Fuentes e imágenes incrustadas. Los enlaces externos (YouTube, Matific, juegos, SharePoint) solo se abren si el estudiante hace clic, y tienen `rel="noopener"`.

## Pendientes y diferencias con la ficha

- La ficha (xlsx) todavía dice roles "leader, recorder, timekeeper, materials manager". Los HTML usan los roles nuevos del control de cambios.
- La ficha mantiene en la semana 3 de Technology la búsqueda de los SDG. El control de cambios la pasó a ESL u horas de proyecto, y así está en los HTML.
- Las fichas del AVA de Number Nest apuntan a `Number-Nest-version-1.1`. Si el AVA pasa a usar este repositorio, hay que cambiar esas URL.
- Videos de Science y ESL: siguen siendo búsquedas de YouTube.

Created by Daniel Elejalde
