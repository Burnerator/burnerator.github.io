---
title: De chatear con la IA a la forja: el bucle ralph y los jueces independientes
date: 2026-12-02
summary: Pedirle código a una IA en un chat se desinfla rápido: el contexto se enturbia y el mismo agente que escribe se autoevalúa. Contamos el salto a un "bucle ralph" —un aprendiz nuevo en cada vuelta— con un juez independiente, y cómo, si pagas varias IAs, montar un consejo que decide por consenso.
tags: forja, ralph, agentes, revisión, multi-modelo
mascot_says: Un aprendiz solo se cansa y se lía. Tres aprendices frescos y un maestro que no toca el martillo: eso ya es forja.
---

**En corto:** "chatear" con una IA para construir software sirve para un rato, pero se desinfla: el contexto se enturbia y el mismo agente que escribe acaba diciendo que su propio código está bien. La alternativa es un **bucle ralph** —un agente **fresco** en cada vuelta, sin arrastrar sesgos, empujando hacia "terminado"— con un **juez independiente** (otro modelo) que aprueba o pide cambios. Y si pagas varias suscripciones (Claude, OpenAI, Gemini, Copilot), puedes montar un **consejo**: cada modelo revisa en frío y el consenso decide. En nuestra propia forja, ese consejo pilló un agujero de seguridad que el agente que escribía daba por bueno.

## El problema de "chatear" para programar

Pegas un error, la IA propone, pegas el siguiente, y así. Al principio vuela. Pero:

- **El contexto se pudre.** Cuanto más larga la conversación, más ruido arrastra el modelo: mezcla intentos viejos, se contradice, "recuerda" cosas que ya cambiaron.
- **Juez y parte.** El mismo agente que escribió el código es quien dice que está bien. Tiene sesgo: sabe lo que *quería* decir, así que se perdona.
- **Tú de niñera.** Acabas revisando cada paso a mano.

## El bucle ralph: un aprendiz nuevo en cada vuelta

La idea (popularizada como "ralph") es simple: en cada iteración arranca un **agente fresco, sin memoria de las vueltas anteriores**, con un objetivo claro —"que esto pase los tests y la revisión"— y el estado actual del trabajo. Hace su vuelta, deja el resultado y "muere". La siguiente vuelta la hace otro agente fresco.

- **No se pudre el contexto:** cada vuelta parte limpia.
- **No acumula sesgo:** nadie se enamora de su propio código de hace tres vueltas.

Converge mejor que una charla infinita, porque cada vuelta ataca el estado real del trabajo, no la conversación.

## El juez independiente: quien escribe no aprueba

El salto de calidad no es solo iterar; es **separar al que escribe del que juzga**. En la forja, el agente escribe, y **otro modelo distinto** revisa el diff en frío y emite un veredicto: aprobar o cambios. Dos reglas:

- **El juez nunca es el autor** ni arrastra su contexto. Se le da solo el diff.
- **El juez no decide el merge:** propone; el humano decide.

¿Por qué importa? Porque un juez independiente ve lo que el autor no quiere ver. En una de nuestras tandas, el juez señaló que el propio control de seguridad se podía saltar en un caso concreto; el agente que escribía lo daba por bueno. Tenía razón el juez, y por eso no se publicó.

## El consejo multi-IA: aprovecha tus suscripciones

Aquí está el truco si pagas varias IAs. Un solo juez también se equivoca —o se "emboba", encontrando aristas cada vez más raras sin cerrar nunca—. La solución es un **consejo**. Para las decisiones de cierre ("¿esto ya está, o falta algo?"), preguntas a varios modelos **en frío** —cada uno ve solo el diff y los hallazgos, ninguno escribió el código— y **el consenso decide**:

- **Claude** (una instancia nueva, sin el contexto de quien orquesta),
- **Codex (OpenAI)**, **Gemini** y **GitHub Copilot**.

Modelos distintos pillan cosas distintas, y el consenso **rompe el bucle de un solo juez**: cuando tres de cuatro dicen "esto se arregla antes", se arregla; cuando dicen "ya está, lo demás son issues", se cierra. Se usan con sus **CLIs** sobre tus suscripciones, así que el coste es de cuota, no de API suelta.

## Guardarraíles (sin esto, no lo hagas)

- **Nunca se mergea sin un humano.** El bucle y el consejo proponen; la puerta la abres tú.
- **Tope de rondas.** Para no perseguir aristas infinitas: al llegar al tope, se cierra o se para y se anota.
- **El juez, aislado del código que revisa.** Si quien juzga ejecuta el código del PR, el PR puede amañar su propio veredicto. Juez con herramientas de confianza, el diff como datos.
- **Nada privado a la nube**, y nada sensible en lo que se publica.

## Cómo empezar

La forja es nuestro laboratorio; lo que aprendemos ahí lo llevamos a **[AI-dev-forge](https://github.com/Burnerator/AI-dev-forge)**, una plantilla abierta (en desarrollo) con las reglas, *skills* y *gates* para montar este flujo en tu proyecto. Empieza pequeño: un repo, el bucle con un agente fresco por vuelta, un juez de otro modelo, y tú con la última palabra en el merge.
