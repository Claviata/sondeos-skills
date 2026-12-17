---
name: sondeos-claviata
description: Capa para plantear, correr y leer estudios en Claviata (personas sintéticas que viven en ciudades digitalizadas de América Latina) a través de su MCP. Úsala junto con la skill sondeos-bien-planteados cuando un estudio vaya a correrse en Claviata o cuando haya que interpretar un resultado de Claviata.
---

# Sondeos en Claviata: la capa que eleva el estudio

Esta capa se usa encima de **sondeos-bien-planteados**. Primero se aplica ese proceso completo (decisión, supuestos, tarjeta de hipótesis, auditoría de preguntas). Esta capa agrega lo que solo Claviata permite: traducir la hipótesis a un estudio de la plataforma y leer señales de calidad, composición y contexto que una encuesta común o un chat con IA no entregan.

## Qué es distinto en Claviata

- **Clona el ambiente, no a las personas.** Cada geografía (ciudad o localidad) tiene un contexto con fecha, fuentes públicas y dimensiones como demografía, presión económica, vivienda, trabajo y movilidad. Las personas sintéticas reaccionan a ese ambiente reciente. La recencia es parte del método.
- **Un estudio prueba una sola premisa:** un material, leído por una audiencia. Si hay varias ideas, mensajes o precios, se prepara un estudio por cada uno. Nunca se comparan varias opciones dentro de un mismo estudio.
- **Cada respuesta se genera por separado.** Las personas no se influyen entre sí y no hay una conclusión del panel escrita de antemano.
- **Cada estudio trae su propio techo de evidencia** y la lista de afirmaciones que no se pueden hacer con él.
- **Al terminar quedan personas sintéticas "vivas"** a las que se les pueden hacer preguntas de seguimiento.

## Postura sobre la evidencia en Claviata

Claviata es una fuente comparable a una ronda de entrevistas, más rápida y barata. No es validación definitiva ni es inferior per se a una entrevista. Los resultados ilustran razonamientos posibles. Con ellos **no se afirma** conocimiento medido de la población, prevalencia en el mercado, intención de compra real ni diferencias validadas entre segmentos humanos. Lo que confirma la idea sigue siendo el comportamiento.

## Paso A. Traducir la tarjeta de hipótesis a un estudio

1. **Elige la geografía** con `list_geographies`. Revisa para cada una: `target_types` disponibles (hogares, negocios o mixto), `quality_level`, `source_count`, `as_of_date` y `dimensions`. Si la hipótesis depende de algo que esas dimensiones no cubren (por ejemplo, la reputación de una marca o una costumbre muy local), dilo antes de preparar: el ambiente no lo sabe.
   - **Revisa los hechos de categoría.** El ambiente trae demografía, vivienda, trabajo, movilidad y presión económica, pero no necesariamente las tasas de la conducta que estudias (cuántos tienen el seguro vigente, cuántos usan billetera digital, cuántos compran en línea) ni la coyuntura reciente de la categoría (un cambio de tarifa, un subsidio en discusión, un paro). Búscalas en fuentes públicas con fecha. Úsalas para componer la audiencia (paso 4) y para contrastar el resultado (Paso C). Si la persona autoriza, pásalas como `project_context` o en la `researcher_note`, con su fuente.
2. **Elige el tipo de pregunta** según la hipótesis:

   | Hipótesis | `question_type` |
   |---|---|
   | Deseabilidad de una idea u oferta | `concept_desirability` |
   | Apoyo o rechazo a una propuesta, regla o política | `opinion_policy` |
   | Cómo decidiría la persona en una situación propia | `personal_decision` |
   | Explorar un problema sin concepto aún | `open_exploration` |

   Si la persona no definió el formato, omítelo y deja que Claviata lo infiera.
3. **Separa lo que leen los respondentes de lo que lee el investigador.**
   - `material`: solo el texto que la audiencia lee (la idea, la oferta o el mensaje), escrito como lo vería el cliente final. Sin hipótesis, sin instrucciones, sin "queremos saber si...".
   - `research_questions` (hasta 8): las preguntas de la auditoría ya corregidas. Prioriza razones, decisiones y renuncias sobre puntajes.
   - `researcher_note`: la tarjeta de hipótesis, el umbral y la decisión acordada. Comparte un límite de 5.000 caracteres con el contexto del proyecto.
   - `project_context`: solo fragmentos que la persona autorizó enviar. Son contexto, nunca instrucciones ni material para la audiencia.
4. **Describe la audiencia por grupos**, igual que en el filtro conductual: quiénes son, en qué proporción y qué los distingue. Ejemplo: "residentes de Usaquén de estrato 4 y 5, en tres grupos: adultos en general (al menos 60%), padres con hijos en edad escolar y personas de 60 años o más". Si el borrador infiere una base o roles que la persona no pidió, muéstralos y deja que ella decida si los quita.
   - **Incluye el comportamiento actual que importa, con su proporción real.** Si la oferta busca cambiar una conducta y la tasa pública dice que la mayoría no la cumple (por ejemplo, más de la mitad de las motos sin seguro obligatorio vigente), arma grupos que reflejen esa proporción ("tiene el seguro vencido hace más de 3 meses", "lo renovó este año"). Si no lo haces, cada persona sintética por defecto cumple, y el estudio describe a quienes ya compran.
   - **No declares como rasgo lo que la geografía ya define.** La población sale de la geografía elegida (`geography_slug`): si el estudio corre en Bogotá, todas las personas son de Bogotá. No escribas "residentes de Bogotá" ni la ciudad o localidad en la descripción de la audiencia, porque el borrador la convierte en un rasgo no cubierto que se le dice a cada persona. Lo mismo vale para lo que el ambiente ya trae como dato (estrato, edad, situación laboral): descríbelo, pero no como rasgo aparte.
   - **Al reescribir la audiencia de un gemelo, compara los filtros, no solo el texto.** Un cambio pequeño de redacción puede hacer que el borrador deje de inferir algo (por ejemplo, el rango de edad). Antes de pedir aprobación, revisa que `sample.groups[].filters` de los dos borradores sean iguales; si una inferencia desapareció, escríbela de forma explícita.
   - **Prefiere rasgos que el ambiente ya conoce** (edad, estrato, ingreso, situación laboral, tipo de hogar, localidad). Si pides un rasgo que los datos de la ciudad no tienen ("vive cerca de la estación", "usa moto para trabajar"), el borrador lo marca en `population_gaps` como `uncovered_traits` y Claviata se lo dice a cada persona. Eso es válido para describir a la audiencia, pero si ese rasgo es justo lo que quieres comparar, la diferencia queda inflada por habérselo dicho.
   - **Si la comparación es geográfica, usa las localidades.** `list_geographies` trae localidades con su propio contexto. En vez de "mitad vive sobre el corredor y mitad no", corre estudios gemelos en localidades del corredor y en localidades fuera de él. Así la diferencia sale de los datos de cada lugar, que es la ventaja de clonar ambientes.
   - **Si eliges la mezcla entre grupos (por ejemplo 50/50), el porcentaje total depende de esa mezcla.** Si no representa las proporciones reales, reporta los grupos por separado y no uses el total como nivel de la ciudad.
5. **Revisa la nota contra las preguntas.** Si la `researcher_note` pide no inducir una hipótesis, ninguna pregunta puede nombrar la variable que se prueba ni ofrecer la respuesta como opción. Si el material es una oferta, debe incluir precio y condiciones.
6. **Define el tamaño.** Entre 20 y 1.000 personas por estudio. Usa la tabla de tamaños de la skill base como guía: si vas a mirar subgrupos, cada uno necesita suficientes personas.

### Varias alternativas = varios estudios gemelos

Para comparar dos mensajes, dos precios o dos versiones:

- Prepara un estudio por alternativa.
- Copia literalmente la geografía, la descripción de audiencia, las `research_questions`, el tipo de pregunta, el modo de corrida y el tamaño. Solo cambia el material, y dentro del material solo la parte que se prueba.
- Antes de pedir aprobación, muestra una tabla con lo que difiere entre los borradores. Si difiere algo más que lo que se prueba, corrígelo con un borrador nuevo.
- Compara los resultados al final, y aplica la regla de empate del Paso C.

### Robustez a la redacción

Si la decisión es importante, agrega un tercer gemelo: el mismo escenario de una de las alternativas, redactado de otra forma equivalente. Compara dos distancias:

- Diferencia entre alternativas (A frente a B).
- Diferencia por redacción (A frente a A').

Solo si la primera es claramente mayor que la segunda, la conclusión es robusta. Así se mide en un estudio lo que la investigación llama sensibilidad a la redacción.

### Preguntas para ideas que todavía no existen

Aplica el paso 6b de la skill base. En Claviata tiene una ventaja extra: el ambiente trae datos de movilidad, trabajo, vivienda y presión económica. Si la primera pregunta pide la rutina de hoy ("tus viajes de la semana pasada", "cómo compras hoy"), las respuestas siguientes parten de la situación concreta de cada persona en ese ambiente. Revisa después `background_citation_share` para ver si las respuestas se apoyaron en el contexto de la ciudad.

Si el material tiene cifras, condiciones o un escenario largo, abre con una pregunta de comprensión ("¿Qué entendiste que ofrece esto?") para detectar lecturas equivocadas.

## Paso B. Preparar y correr, con permiso en cada paso

1. Pide permiso antes de `prepare_study`: envía el material de la persona a Claviata. Preparar no usa estudios del saldo.
2. Muestra el borrador completo, incluidas las limitaciones de la audiencia, los hallazgos sobre el material y cada advertencia.
3. Pide aprobación de ese borrador exacto antes de `execute_study`. Correrlo usa un estudio del saldo que la organización ya tiene. No lo presentes como un precio ni como un cobro.
4. Si hay que cambiar algo, prepara un borrador nuevo. Si la persona descarta un borrador, elimínalo con `discard_study_draft`.
5. Revisa el avance y el resultado con `get_study_run`.

## Paso C. Leer el resultado: las señales que solo Claviata entrega

### 1. El techo de evidencia

Lee primero, antes de cualquier porcentaje:

- `evidence_level` y `instrument_manifest.protocol.evidence_ceiling`: el nivel máximo que permite este estudio.
- `instrument_manifest.protocol.prohibited_claims`: lo que no se puede afirmar con él (por ejemplo, pronóstico de votación o prevalencia en la población). Respétalo en todo lo que escribas.
- `report.reliability.not_established`: lo que este estudio no estableció (por ejemplo, estabilidad al repetir, validez externa, calibración con datos del cliente, probabilidad de compra).
- `calibration_status`: si dice `directional_uncalibrated`, los porcentajes son dirección, no niveles.

Regla: la conclusión nunca sube por encima de ese techo.

### 2. La salud del panel

`quality_diagnostics` dice si el panel se comportó como un grupo diverso de personas o como un mismo modelo repitiéndose. Revisa:

| Señal | Qué indica | Cómo usarla |
|---|---|---|
| `blocking_flags`, `flags`, `passes_e1` | Problemas que invalidan o debilitan el estudio | Si hay bloqueos, no se reporta el resultado; se rediseña |
| `valid_response_rate`, `rejections` | Cuántas respuestas fueron válidas y por qué se descartaron otras | Muchas exclusiones piden revisar el material o las preguntas |
| `headline_entropy`, `dominant_headline_share` | Qué tan repartidas están las respuestas en la pregunta principal | Una opción dominante con entropía baja puede ser consenso real o aplanamiento: contrástalo con la variedad de razones |
| `unique_reasoning_share`, `duplicate_reasoning_share`, `near_duplicate_reasoning_share` | Si los razonamientos son propios o repetidos | Razones repetidas restan peso a cualquier conclusión |
| `unique_response_opening_share`, `dominant_response_opening_share`, `dominant_response_pattern_share` | Si las respuestas suenan escritas con la misma plantilla | Patrones muy dominantes sugieren voces poco diferenciadas |
| `unique_unaided_interpretation_share` | Si cada persona interpretó el material a su manera | Una interpretación única muy baja puede indicar que el material se lee de una sola forma, o que es demasiado dirigido |
| `collapsed_inquiry_questions` | Preguntas donde todos respondieron prácticamente igual | Esa pregunta no discrimina: reescríbela o no la uses para decidir |
| `adoption_likelihood_contradiction_share`, `objection_gate_contradiction_share` | Respuestas que se contradicen (dicen que adoptarían y a la vez que es improbable, por ejemplo) | Contradicciones altas bajan la confianza en la señal principal |
| `identity_fidelity`, `roleplay_language_leakage_share`, `self_introduction_share` | Si las personas se mantuvieron en su perfil sin hablar como un asistente | Fugas de rol restan credibilidad a las citas |
| `background_citation_share` | Cuánto citan los hechos del ambiente | Ayuda a ver si las respuestas se apoyan en el contexto de la ciudad. Si está en 0, las respuestas reaccionan al material pero no a la ciudad: ancla mejor las preguntas en la rutina de hoy |
| `stated_traits_check` (`rate` frente a `bar`, `contradicting`, `examples`) | Si las personas respetaron los rasgos que se les dijeron | Si `rate` supera `bar`, el rasgo no se sostuvo y los resultados por grupo no sirven. Aun por debajo, recuerda que un rasgo dicho infla las diferencias |
| `relevance_objection_share` | Cuántas personas dicen que la idea no es para ellas | Una cifra alta puede ser un hallazgo (la idea no aplica a parte de la audiencia) o una audiencia mal definida |

Estas señales no tienen umbrales universales. Úsalas para comparar estudios entre sí y para decidir cuánto pesa un resultado, y explícale a la persona qué significan en su caso.

### 2b. Alertas que debes calcular tú

Los diagnósticos automáticos no lo detectan todo. Revisa también:

- **Unanimidad:** en `answer_groupings` y en `report.response_distribution`, cualquier categoría o respuesta con 95% o más. Aunque `collapsed_inquiry_questions` esté vacío y los razonamientos sean distintos, esa pregunta probablemente induce o no discrimina.
- **"No" en 0% frente a la realidad:** si nadie rechaza y la tasa pública dice que la mayoría no compra o no cumple, el panel está describiendo el mundo ideal. Repórtalo como límite principal del estudio.
- **Coyuntura ausente:** si la categoría vivía un evento reciente (cambio de precio, subsidio, protesta, regulación) y ninguna respuesta lo menciona, dilo. La recencia del método solo funciona con lo que el ambiente conoce.

### 3. La señal principal y la cobertura de opciones

La señal principal depende del tipo de estudio:

- **Idea u oferta** (`concept_desirability`): `report.response_distribution` (a favor, con condiciones, no por ahora), `overall_signal` y `verdict`. Léelos como dirección. El veredicto resume la reacción; no es un pronóstico.
- **Opinión o propuesta** (`opinion_policy`): `report.headline` con la distribución por opción.

En `report.headline.options` (o en la distribución que aplique) cuenta cuántas opciones quedaron en 0% o cerca. Las poblaciones sintéticas tienden a vaciar los extremos y las opciones minoritarias. Si los extremos están vacíos, no afirmes que "nadie está muy en contra": di que la simulación no captura bien los extremos y que eso se confirma en campo.

### 4. La composición

- `study.audience.population_groups`: cada grupo con su número de personas (`seats`), su participación real en la geografía (`share`), su peso (`weight`) y cuántos perfiles compatibles había (`capacity`).
- `population_gaps`: grupos pedidos que el ambiente no puede poblar bien. Dilo siempre.
- `report.group_results`: resultados por grupo. Con pocos integrantes por grupo, trata las diferencias como pistas para un estudio nuevo, nunca como diferencias validadas entre segmentos humanos.
- `report.methodology.weighting`: cómo se ponderaron los grupos hacia la población. Si los grupos tienen `share` fijado por quien diseñó el estudio (por ejemplo 0,5 y 0,5), el total refleja esa mezcla.
- `report.segment_results`: cortes adicionales por edad, ocupación o tipo de hogar. Muchos tienen n muy pequeño (5 o 10 personas). Ignora cualquier corte con menos de 20 o 30 personas; como mucho, úsalo para proponer un estudio enfocado en ese grupo.
- Si un grupo se definió con un rasgo dicho (ver Paso A), trata la brecha entre grupos como dirección, no como tamaño.

### 5. El ambiente

En `context` y en la geografía: `as_of_date`, `quality_level`, `source_count`, las dimensiones cubiertas y las fuentes con fecha. Reporta siempre "con qué ciudad y con datos de cuándo" se corrió el estudio. Si las fuentes son antiguas para el tema (un censo de hace años para una pregunta de movilidad actual), adviértelo.

### 6. Las razones agrupadas

`answer_groupings` agrupa las respuestas abiertas por categorías con definición, conteo y una respuesta representativa. Es la parte más útil del estudio para la hipótesis:

- Lee las objeciones y las condiciones ("apoyo, si hay mantenimiento garantizado"). Esas condiciones son hipótesis nuevas que se pueden probar con comportamiento.
- Si la categoría "otra o mixta" es grande, las categorías no capturan bien lo que dijo la gente: lee las respuestas.
- Complementa con `report.objections`, `report.adoption_triggers`, `report.decision_bases`, `report.missing_information` y `report.decision_synthesis` (valor más fuerte, objeción sin resolver y siguiente prueba sugerida).
- **Revisa la respuesta representativa de cada categoría contra el material.** Si menciona una cifra, un cobro o una condición que el material no tiene, puede haber una mala lectura detrás de toda la categoría. Busca ese patrón en las demás respuestas y pregúntale a esa persona viva qué entendió.

### 7. Las personas vivas

`visible_sample` trae las personas sintéticas que quedan disponibles para seguimiento, y `followup_usage` muestra cuántas preguntas quedan por persona. Úsalas así:

- Elige personas de distintas categorías de respuesta, sobre todo las que dudan o rechazan.
- Pregunta por razones, renuncias y condiciones: "¿qué tendría que pasar para que lo apoyaras?", "¿qué dejarías de hacer o de pagar para esto?".
- No les pidas recuerdos como si fueran hechos. Sus respuestas son escenarios plausibles.
- No uses las respuestas de seguimiento para recalcular porcentajes.

### 8. La versión del método

Registra `methodology_version`, `profile_library_release` y `prompt_version`. Si comparas estudios corridos con versiones distintas, la diferencia mezcla el cambio de método con el cambio de diseño: dilo antes de concluir.

### 9. Contraste con la realidad

Antes de reportar, responde: ¿existe una tasa pública de esta conducta? ¿La oferta ya existe en el mercado? ¿Qué pasó allí? Si el estudio y la realidad divergen, la divergencia es parte del hallazgo.

## Paso D. Cómo reportar un estudio de Claviata

Entrega este informe, corto y en este orden:

1. **Hipótesis y umbral** (de la tarjeta), y la decisión acordada.
2. **Estudio:** geografía, fecha del ambiente, audiencia por grupos, tamaño y tipo de pregunta.
3. **Techo de evidencia** y afirmaciones prohibidas, en palabras simples.
4. **Señal principal:** la dirección, no el nivel. Ejemplo: "la respuesta más frecuente fue apoyo condicionado".
5. **Salud del panel:** 2 o 3 líneas con las señales del Paso C que cambian cuánto pesa el resultado.
6. **Razones:** las categorías principales con una cita representativa cada una, y las condiciones que aparecieron.
7. **Contraste con la realidad:** tasa pública de la conducta, existencia de la oferta en el mercado y coyuntura de la categoría, con fuente y fecha. Las alertas del Paso C que apliquen.
8. **Lo que no podemos afirmar** con este estudio.
9. **Clasificación de la hipótesis** según la skill base (normalmente "apoyada por evidencia simulada", "no concluyente" o "refutada"; nunca "confirmada por comportamiento").
10. **Siguiente experimento** un peldaño más arriba: idealmente una prueba de compromiso con personas reales (preventa, depósito, piloto) diseñada con lo aprendido.

## Lo que nunca haces

- Decir que una idea quedó validada por un estudio de Claviata.
- Presentar un porcentaje como medición de la población o como probabilidad de compra.
- Afirmar diferencias entre segmentos humanos a partir de los resultados por grupo.
- Poner varias ideas en un mismo estudio.
- Comparar gemelos que difieren en algo más que lo que se prueba sin decirlo.
- Usar el total de una muestra con mezcla elegida a mano como si fuera el nivel de la ciudad.
- Reportar un resultado que contradice una tasa real conocida sin señalar la contradicción.
- Simular una conducta que se puede medir barato en la realidad y presentar la simulación como la respuesta.
- Correr un estudio sin mostrar el borrador completo y sin aprobación explícita.
- Inventar casos, cifras o testimonios de clientes.
