---
title: "Lección 10: Repaso y siguientes pasos"
description: "Repasa el flujo de la aplicación, los dos hitos de PR, los ejercicios de lienzo y las prácticas de calidad reutilizables; después, explora otros recursos."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Has utilizado la aplicación GitHub Copilot durante un flujo de trabajo continuo de Tailspin Toys. Has:

- conectado un repositorio, explorado el espacio de trabajo y el backlog precargado de la aplicación, y probado un chat rápido;
- iniciado una sesión específica de valoraciones por estrellas, revisado el resultado en un lienzo de navegador y combinado manualmente tu primera solicitud de incorporación de cambios (PR);
- partido de la incidencia de filtrado, definido el enfoque en modo **Plan**, implementado la función con **Autopilot** y revisado el resultado en modo **Interactive**;
- orientado al agente con instrucciones personalizadas, personalizado la aptitud `quality-checks` existente y la has utilizado para ejecutar pruebas unitarias, lint y comprobaciones de tipos;
- añadido el servidor Playwright Model Context Protocol (MCP) y lo has utilizado para explorar el filtrado en un navegador real;
- creado y seleccionado un agente personalizado de control de calidad (QA) para evaluar los requisitos, la cobertura, los resultados de la aptitud y las pruebas en el navegador;
- revisado el cambio completo de filtrado y autorizado **Agent Merge** para la segunda PR;
- utilizado el lienzo Database Explorer existente y, después, creado y probado un lienzo de clasificación respaldado por el repositorio.

## Lo que has entregado

El taller incluye dos hitos de PR, cada uno en su propia rama creada desde `main` actualizado:

1. **Valoraciones por estrellas**: muestra en las tarjetas de juegos el valor de `starRating` y un estado explícito para los juegos sin valorar.
2. **Filtrado y flujo de trabajo de calidad**: implementa los filtros, actualiza las instrucciones y las aplica a la función, personaliza el informe de `quality-checks`, crea un perfil de QA e incluye las pruebas correspondientes.

Desde la planificación del filtrado hasta la creación de su PR, has usado la misma sesión, árbol de trabajo y rama. Para agilizar el taller, reunimos todo ese trabajo en una sola PR. Después utilizaste el lienzo Database Explorer y creaste un lienzo de clasificación respaldado por el repositorio sin repetir el flujo de las solicitudes de incorporación de cambios.

## Distintos tipos de verificación

Has comprobado el código de varias maneras: con pruebas automatizadas, inspeccionándolo en el navegador y dejando que Copilot lo explorara mediante MCP. La aptitud `quality-checks` ejecutó las pruebas unitarias, el lint y las comprobaciones de tipos, y presentó los resultados con el nuevo formato. QA combinó esos resultados con una revisión de los requisitos y la cobertura antes de crear la PR.

Las pruebas nuevas deben cubrir carencias reales; si una ejecución de QA determina que no hacen falta pruebas, también puede ser correcto. Las herramientas ausentes, las comprobaciones omitidas y los errores son bloqueos visibles, no resultados satisfactorios. Revisa el código y las pruebas de verificación antes de autorizar la combinación y vuelve a recopilar las pruebas afectadas después de hacer cambios.

## Prácticas recomendadas

El contexto y las herramientas que proporcionas influyen en el trabajo de Copilot. En este taller has actualizado las instrucciones, personalizado una aptitud, creado un perfil de QA, configurado un servidor MCP y creado un lienzo. Reutiliza estas personalizaciones entre sesiones y ajústalas a medida que cambien las necesidades del equipo. Las instrucciones establecen estándares, las aptitudes describen tareas repetibles, los agentes personalizados definen roles especializados, los servidores MCP conectan herramientas externas y los lienzos proporcionan superficies interactivas compartidas. Revisa los cambios y los resultados de las herramientas, no solo el resumen del agente.

Elige el **modo y el modelo** adecuados para la tarea. Usa **Plan** para definir un enfoque antes de empezar, **Interactive** para seguir de cerca los cambios concretos y **Autopilot** solo para tareas aisladas y bien delimitadas. Elige un modelo más rápido para ediciones rutinarias y uno más capaz, con mayor esfuerzo de razonamiento, para tareas complejas.

El contexto sigue siendo tan importante como la infraestructura. Describir claramente *qué* quieres crear, *por qué* y *cómo* influye de manera significativa en el resultado. Los chats rápidos son un buen lugar para definir una idea antes de dedicarle una sesión completa.

## Más opciones para explorar

Ya has completado el flujo de trabajo principal. Estas son algunas funciones más que puedes probar:

- [**Automatizaciones**][using-automations] para tareas recurrentes o bajo demanda, como resumir el trabajo reciente. Revisa la programación, los permisos y el alcance antes de adoptar una; crear una automatización es un paso posterior, no parte de este taller.
- **Rubber duck** para analizar un problema y recibir comentarios útiles antes de desarrollar.
- [`/chronicle`][chronicle] para generar una narración de lo ocurrido en una sesión.
- [Usar tu propia clave (BYOK)][byok] para utilizar modelos de tu propio proveedor, incluidos modelos locales mediante Ollama, Foundry Local o LM Studio.
- [Vínculos profundos][deep-links] para abrir la aplicación directamente en un repositorio, una sesión o una indicación.

## Siguientes pasos

La mejor forma de mejorar con cualquier herramienta es seguir utilizándola. Úsala para código de producción, proyectos personales o esa pequeña aplicación que llevas años pensando en crear. Comparte lo que aprendas con el equipo y aprende de sus experiencias. Como siempre, explora la documentación.

Si quieres explorar más elementos del ecosistema de GitHub Copilot, consulta el [recorrido de VS Code][vscode-harness], el [recorrido de Copilot CLI][cli-harness] o el [recorrido del agente en la nube][cloud-harness].

## Recursos

- [Acerca de la aplicación GitHub Copilot][about-copilot-app]
- [Introducción a la aplicación GitHub Copilot][getting-started]
- [Personalizar la aplicación GitHub Copilot][customize]
- [Utilizar automatizaciones][using-automations]
- [Trabajar con extensiones de lienzo][canvas-docs]

[vscode-harness]: ../../vscode/
[cli-harness]: ../../cli/
[cloud-harness]: ../../cloud/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[customize]: https://docs.github.com/copilot/how-tos/github-copilot-app/customize-github-copilot-app
[using-automations]: https://docs.github.com/copilot/how-tos/github-copilot-app/using-automations
[canvas-docs]: https://docs.github.com/copilot/how-tos/github-copilot-app/working-with-canvas-extensions
[chronicle]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/chronicle
[byok]: https://docs.github.com/copilot/how-tos/github-copilot-app/use-byok-models
[deep-links]: https://docs.github.com/copilot/how-tos/github-copilot-app/open-with-deep-links
