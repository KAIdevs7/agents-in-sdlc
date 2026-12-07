---
title: "Lección 6: Validar la funcionalidad con Playwright MCP"
description: "Configura Playwright MCP mediante Customize y observa el filtrado en un navegador desde el árbol de trabajo existente de la función."
authors:
  - geektrainer
lastUpdated: 2026-07-09
---

Como ya hemos señalado, programar no consiste únicamente en escribir código. Hay que trabajar con datos y servicios externos, e incluso permitir que Copilot utilice automatizaciones adicionales. Aquí entran en juego los servidores MCP. Permiten que Copilot vaya más allá de las funciones integradas en la aplicación y le proporcionan más herramientas y servicios.

En esta lección:

- entenderás qué es el Model Context Protocol (MCP) y cómo lo utiliza la aplicación GitHub Copilot;
- añadirás el servidor Playwright MCP;
- pedirás al agente que controle un navegador y explore la función de filtrado.

## Situación

Las pruebas unitarias y de extremo a extremo son importantes, pero para validar las actualizaciones de la interfaz hay que interactuar con ella. Quieres que Copilot pueda utilizar el sitio web como lo haría una persona y automatizar aún más el proceso de cambio, para tener más seguridad de que las actualizaciones se comportan como esperas.

## ¿Qué es el Model Context Protocol (MCP)?

El [Model Context Protocol (MCP)][mcp-blog-post] permite que los agentes de IA se comuniquen con herramientas y servicios externos. Con MCP, los agentes pueden acceder a información actualizada mediante recursos y realizar acciones en tu nombre mediante herramientas.

El acceso a estas herramientas y recursos se realiza a través de un servidor MCP, que actúa como puente entre el agente de IA y las herramientas y servicios externos. El servidor MCP gestiona la comunicación entre el agente y las herramientas externas, como las API existentes o las herramientas locales, por ejemplo, los paquetes de NPM. Cada servidor MCP proporciona un conjunto distinto de herramientas y recursos al agente.

Algunos servidores MCP populares:

- **[Servidor MCP de GitHub](https://github.com/github/github-mcp-server)**: proporciona acceso a un conjunto de API para gestionar repositorios de GitHub. Permite al agente realizar tareas como crear repositorios, actualizar los existentes y gestionar incidencias y solicitudes de incorporación de cambios.
- **[Servidor Playwright MCP][playwright-mcp-server]**: proporciona funciones de automatización del navegador mediante Playwright. Permite al agente realizar tareas como visitar páginas web, rellenar formularios y seleccionar botones.

Hay muchos otros servidores MCP que proporcionan acceso a distintas herramientas y recursos. GitHub aloja un [registro de MCP](https://github.com/mcp) para facilitar la búsqueda y las contribuciones al ecosistema.

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia del proyecto. Antes de usar uno, revisa su código fuente, comprueba quién lo publica y valora las implicaciones de seguridad. Utiliza únicamente servidores MCP de confianza y ten cuidado al conceder acceso a recursos u operaciones sensibles.

## Añadir el servidor Playwright MCP

Los servidores MCP se gestionan desde **Customize** en la barra lateral. Los servidores configurados para tus repositorios o Copilot CLI quizá ya estén disponibles en la aplicación, así que comprueba si existe uno antes de añadir otro. La [documentación de personalización de la aplicación][customize-app] explica las opciones disponibles.

1. Selecciona **Customize** en la barra lateral.
2. Abre el menú desplegable **All types**, selecciona **MCP** y, después, comprueba en **Installed** si ya hay un servidor Playwright.
3. Si Playwright no está instalado, busca **Playwright** entre los servidores disponibles y selecciona **Add server**.
4. Revisa quién publica el servidor, la configuración y las solicitudes de instalación antes de aprobarlas. Sigue las instrucciones para añadirlo; las directivas de la organización o la falta de requisitos previos pueden impedir la configuración.
5. Vuelve a la sesión de filtrado en modo **Interactive** y confirma que las herramientas de Playwright MCP están disponibles.

Si la configuración falla, resuelve el problema de configuración o permisos antes de continuar.

## Pedir a Copilot que explore la función con Playwright

La incidencia y las decisiones de planificación ya están en el contexto. Detén cualquier servidor de desarrollo que hayas iniciado antes de pedir a Copilot que inicie uno.

1. Usa esta indicación para pedir a Copilot que valide la nueva función:

    ```plaintext
    Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
    ```

> [!NOTE]
> No es obligatorio indicar a Copilot que utilice un servidor MCP concreto; normalmente encontrará el adecuado según el contexto actual. Aun así, nunca está de más señalarle algo que consideres importante.

2. Observa cómo trabaja.

Copilot iniciará el servidor, abrirá un navegador e interactuará con el sitio. Cuando termine, detendrá el servidor y te proporcionará un informe.

## Resumen y siguientes pasos

¡Enhorabuena! Has usado el servidor Playwright MCP para explorar la función en un navegador real desde la aplicación GitHub Copilot. En resumen:

- has aprendido qué es el Model Context Protocol (MCP) y cómo lo utiliza la aplicación GitHub Copilot;
- has añadido el servidor Playwright MCP;
- has pedido al agente que controle un navegador y explore la función de filtrado.

A continuación, [crearás un agente personalizado de QA][next-lesson] que combinará la aptitud y las herramientas del navegador en un rol especializado.

## Recursos

- [¿Qué es MCP y por qué habla todo el mundo de ello?][mcp-blog-post]
- [Servidor Playwright MCP de Microsoft][playwright-mcp-server]
- [Configurar servidores MCP en la aplicación GitHub Copilot][customize-app]

[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[customize-app]: https://docs.github.com/copilot/how-tos/github-copilot-app/customize-github-copilot-app
