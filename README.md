# Sondeos bien planteados

Dos skills abiertos para plantear hipótesis y preguntas cuando quieres sondear una idea, una oferta, un precio o un mensaje con una población concreta. Los publica [Claviata](https://claviata.com).

Una pregunta mal hecha da una respuesta que no existe. Estos skills convierten lo que la investigación de mercados y la metodología de encuestas ya demostraron en un proceso que tu asistente de IA puede seguir paso a paso: de la idea a una hipótesis con umbral, de la hipótesis a preguntas sin sesgo, y de las respuestas a una decisión.

## Los skills

| Skill | Para qué sirve | Qué necesitas |
|---|---|---|
| [`sondeos-bien-planteados`](skills/sondeos-bien-planteados/SKILL.md) | Plantear la decisión, las hipótesis, el método, la muestra, las preguntas y el análisis. Funciona con entrevistas, encuestas o personas sintéticas. | Cualquier asistente de IA. |
| [`sondeos-claviata`](skills/sondeos-claviata/SKILL.md) | Llevar ese planteamiento a un estudio en Claviata y leer las señales que solo la plataforma entrega: el contexto de la ciudad, hasta dónde llega la evidencia, la salud del panel y los estudios gemelos. | Una cuenta de Claviata y su conector (MCP). Úsalo junto con el primero. |

## Cómo instalarlos

**Con un solo comando (Claude Code, Cursor, Codex y otros agentes).** Necesitas Node.js:

```bash
# Los dos skills
npx skills add Claviata/sondeos-skills --all

# Solo uno
npx skills add Claviata/sondeos-skills --skill sondeos-bien-planteados
npx skills add Claviata/sondeos-skills --skill sondeos-claviata
```

El comando te pregunta en qué agentes instalarlos. Agrega `-g` para instalarlos en tu usuario y no solo en el proyecto.

**Claude (app web o de escritorio).** Comprime la carpeta de cada skill (por ejemplo `skills/sondeos-bien-planteados/`) en un archivo `.zip` y agrégalo como skill personalizado desde la configuración de Claude.

**Claude Code.** Copia las carpetas en tu directorio de skills:

```bash
cp -r skills/sondeos-bien-planteados ~/.claude/skills/
cp -r skills/sondeos-claviata ~/.claude/skills/
```

**Otros asistentes (ChatGPT, Gemini u otros).** Pega el contenido de `SKILL.md` como instrucciones personalizadas o como el primer mensaje de la conversación.

## Cómo usarlos

Pídele a tu asistente algo como:

- "Quiero validar si las tiendas de barrio pagarían por un datáfono sin arriendo. Ayúdame a plantear el sondeo."
- "Revisa estas preguntas de encuesta y dime cuáles tienen sesgo."
- "Prepara este estudio en Claviata y ayúdame a leer el resultado." (con la capa Claviata)

## La postura sobre la evidencia

Ninguna fuente, real ni sintética, dice con exactitud lo que la gente hará. Encuestas, entrevistas y simulaciones sirven para entender razones, priorizar y descartar. Lo que confirma una idea es el comportamiento: una preventa, un depósito, un pago. Los dos skills están escritos con esa regla.

## Licencia

MIT. Úsalos, adáptalos y compártelos. Si los mejoras, nos encantaría saberlo: abre un issue o un pull request.

---

Claviata es una marca de DEONEXO S.A.S. · [claviata.com](https://claviata.com)
