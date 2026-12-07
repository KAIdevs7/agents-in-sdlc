---
title: "Lección 9: Explorar y crear lienzos"
description: "Utiliza el lienzo Database Explorer existente y, después, crea y revisa un lienzo de clasificación respaldado por el repositorio."
authors:
  - geektrainer
lastUpdated: 2026-09-17
---

Hasta ahora has dirigido a los agentes mediante el chat. Sin embargo, gran parte del trabajo no reside en una conversación, sino en un tablero, un documento o una lista de comprobación. Los **lienzos** ofrecen al agente y a ti una superficie compartida para ese tipo de trabajo, directamente en la aplicación. En esta lección utilizarás primero un lienzo incluido con Tailspin Toys y, después, crearás otro para el backlog que has estado abordando.

En esta lección:

- comprenderás qué es un lienzo y cuándo utilizarlo;
- utilizarás el lienzo Database Explorer existente para examinar los datos del proyecto;
- crearás un lienzo compartido con un tablero Kanban para clasificar el backlog;
- examinarás y probarás el nuevo lienzo sin implementar otra función.

## Situación

Tailspin Toys ya incluye un lienzo para explorar su base de datos. Después de utilizarlo para comprender cómo transforma un lienzo los datos del proyecto en una superficie interactiva, crearás un tablero reutilizable para elegir en qué trabajar a continuación sin iniciar otra función.

## ¿Qué es un lienzo?

Un [lienzo][canvas-docs] es una superficie interactiva compartida para un recurso de trabajo, como un plan, un tablero de clasificación, una lista de comprobación de versiones, un panel o un documento. Aunque el chat resulta útil para describir intenciones y razonar sobre ambigüedades, la mayor parte del trabajo se realiza en una *superficie*. Los lienzos permiten colaborar con el agente directamente en ella.

Los lienzos son **bidireccionales**: el agente puede actualizarlos mientras trabaja y tú puedes editar la misma superficie. Cuando creas un lienzo, el agente lo genera según tu indicación y tu flujo de trabajo. Después puedes pedirle que añada, elimine o revise funciones. Una vez creado, el lienzo se abre en el panel derecho de la aplicación.

Algunos ejemplos habituales:

- **Lienzos de Markdown** para planificar el día y priorizar incidencias y solicitudes de incorporación de cambios.
- **Tableros Kanban con agentes** en los que personas y agentes añaden tarjetas y desplazan el trabajo entre columnas.
- **Tableros de clasificación de incidencias** que resumen las incidencias principales y los temas recurrentes de un repositorio.

## ¿Por qué utilizar un lienzo?

Utiliza un lienzo cuando una tarea requiera estructura, iteración y verificación, y el chat por sí solo no sea suficiente. Un lienzo permite:

- basar el trabajo del agente en un recurso real que se adapte al flujo de trabajo;
- orientar o corregir el trabajo directamente en la superficie compartida y, después, permitir que el agente continúe a partir de tus cambios;
- inspeccionar el progreso mediante cambios visibles en un recurso, no solo en las respuestas del chat.

## Utilizar el lienzo Database Explorer

Empieza con el lienzo Database Explorer existente del proyecto. Utilizar un ejemplo funcional permite observar cómo se comporta un lienzo limitado al repositorio antes de crear uno propio.

1. Confirma que la solicitud de incorporación de cambios (PR) de filtrado se ha combinado y actualiza la rama `main` local.
2. Vuelve a la aplicación GitHub Copilot y selecciona **Home screen**.
3. Confirma que `tailspin-toys` es el repositorio seleccionado.
4. Crea una sesión en un **new working tree** basado en `main` actualizado y selecciona el modo **Interactive**.
5. Pide a Copilot que prepare la base de datos local si es necesario y abra el lienzo existente sin modificarlo:

    ```plaintext
    Set up the local database if needed, then open the repository's Database Explorer canvas. Do not change any files.
    ```

6. En Database Explorer, examina las tablas disponibles y selecciona `games`.
7. Ejecuta una consulta de solo lectura que muestre cinco juegos con valoraciones altas:

    ```sql
    SELECT title, star_rating
    FROM games
    ORDER BY star_rating DESC
    LIMIT 5;
    ```

8. Confirma que los resultados contienen cinco juegos como máximo, ordenados por valoración descendente.
9. Abre **Files** y examina `.github/extensions/database-explorer/extension.mjs`. Observa cómo se guarda el lienzo con el proyecto y restringe las consultas a instrucciones `SELECT` y `WITH` de solo lectura.
10. Confirma que la sesión no contiene cambios en archivos.

## Crear un lienzo para clasificar incidencias

Ahora crea otro tipo de superficie compartida. Si guardas el lienzo de clasificación en el ámbito del proyecto, se convierte en un recurso del repositorio que el equipo puede revisar y reutilizar.

1. En la misma sesión, introduce `/create-canvas` y describe el lienzo que quieres crear:

   ```plaintext
   Create a Kanban triage canvas for this repo's open issues and save it under .github/extensions/. Highlight the three issues you'd prioritize and explain why, with the rest below. Include summaries and links.

   Give each card an "Add to current context" action that adds the issue details without starting work or changing the issue. Make it keyboard-accessible and open it so I can try it.
   ```

Copilot crea la extensión del lienzo en `.github/extensions` y abre la superficie compartida en el panel derecho de la aplicación. La extensión generada es contenido ejecutable del repositorio, no solo un recurso visual, así que a continuación revisarás sus archivos y su comportamiento.

## Examinar y probar el lienzo

Antes de compartirlo, compara el lienzo con las incidencias reales del repositorio y prueba sus controles. Así confirmarás que el contenido es preciso, la interacción es accesible y la acción de la incidencia añade contexto sin iniciar trabajo.

1. Abre **Changes** y confirma que la definición del lienzo está respaldada por el repositorio, bajo `.github/extensions/`, y no guardada solo para tu usuario o sesión. Comprueba que las extensiones existentes y los archivos de la aplicación no han cambiado.
2. Compara el tablero con las incidencias abiertas reales y evalúa las explicaciones de la clasificación.
3. Comprueba que las tarjetas y los controles se leen con claridad y se pueden utilizar con el teclado.
4. Selecciona **Add to current context** en una incidencia y confirma que solo sus detalles se añaden a la conversación. No debe iniciarse ninguna implementación ni cambiar el estado de la incidencia.
5. Revisa las correcciones y pide a Copilot que ejecute la validación existente que corresponda a los archivos modificados. Anota los resultados y los bloqueos; no des por hecho que la superficie interactiva es correcta solo porque se ha abierto.
6. Si el lienzo necesita cambios, solicita mejoras específicas dentro del alcance de clasificación y vuelve a ejecutar las comprobaciones afectadas. No implementes ninguna de las incidencias del backlog como parte de este trabajo del lienzo.

El taller termina antes de crear otra PR porque ya has practicado tanto la combinación manual como Agent Merge. En producción, revisa y combina el lienzo mediante el proceso habitual del equipo antes de que otras personas dependan de él.

## Resumen y siguientes pasos

Has creado y reutilizado una superficie compartida en la que puedes colaborar con el agente. En esta lección:

- has comprendido qué es un lienzo y cuándo utilizarlo;
- has usado el lienzo Database Explorer existente para examinar los datos del proyecto;
- has creado un lienzo compartido con un tablero Kanban para clasificar el backlog;
- has examinado y probado el nuevo lienzo sin implementar otra función.

Con el backlog organizado, [repasarás todo lo que has creado y explorarás los siguientes pasos][next-lesson].

## Recursos

- [Trabajar con extensiones de lienzo en la aplicación GitHub Copilot][canvas-docs]
- [Lienzos en Awesome Copilot][awesome-copilot-canvases]
- [Acerca de la aplicación GitHub Copilot][about-copilot-app]

[next-lesson]: ../10-review/
[canvas-docs]: https://docs.github.com/copilot/how-tos/github-copilot-app/working-with-canvas-extensions
[awesome-copilot-canvases]: https://awesome-copilot.github.com/extensions/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
