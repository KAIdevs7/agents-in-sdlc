---
title: "Ejercicio 6: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
next: false
---

| [← Lección anterior: Supervisar y gestionar agentes][previous-lesson] |
| :-- |

## Revisar el trabajo

Durante este laboratorio has trabajado con GitHub Copilot en varias tareas para mejorar la experiencia de usuario. Has usado el modo de agente para añadir filtros en el cliente y el servidor, el servidor Playwright MCP para probarlos manualmente en un navegador y, después, un agente personalizado para implementar funciones de accesibilidad —controles para los modos de alto contraste y claro— y has dirigido la sesión en curso para ampliar el trabajo. Ahora publicarás esos cambios locales y los revisarás como lo haría tu equipo.

### Situación

Los fundamentos del diseño de software y DevOps no cambian con la llegada de la IA generativa. Aun así, es necesario revisar de verdad todo lo que genera Copilot. Vamos a enviar los cambios de accesibilidad desde tu Codespace, abrir una solicitud de incorporación de cambios y revisar las diferencias antes de incorporar al resto del equipo.

## Publicar las funciones de accesibilidad

Los controles para los modos de alto contraste y claro que implementaste con el agente personalizado de accesibilidad en el [ejercicio 4][exercise-4] y el [ejercicio 5][exercise-5] están en tu Codespace como cambios confirmados mediante commits. Vamos a enviarlos a una rama y a abrir una solicitud de incorporación de cambios para que el resto del equipo pueda revisarlos.

1. Vuelve a tu Codespace.
2. Abre la vista **Source Control** en VS Code.
3. Comprueba que los cambios de accesibilidad están confirmados. Si tienes cambios sin confirmar del ejercicio 5, prepáralos y confírmalos ahora con un mensaje descriptivo, como `Add high-contrast and light-mode toggles`.
4. Publica la rama seleccionando **Publish Branch** (o abre el menú **...** y selecciona **Push**).
5. VS Code te ofrecerá abrir la rama nueva en github.com. Acepta la propuesta o ve manualmente al repositorio y selecciona **Compare & pull request** en el aviso de la rama.
6. Escribe un título claro, como `Add high-contrast and light-mode toggles`, y una descripción breve que explique qué se ha hecho y por qué.
7. Selecciona **Create pull request**.
8. Cuando se abra la PR, selecciona **Files changed** para revisar todo el trabajo. Presta especial atención a:
   - los componentes de interfaz que permiten alternar entre modos;
   - el uso del almacenamiento local para conservar las preferencias del usuario;
   - los cambios de CSS o de estilos para los modos de alto contraste y claro;
   - los atributos de accesibilidad (etiquetas ARIA, navegación con el teclado, etc.);
   - el código JavaScript o TypeScript que gestiona los cambios de modo.

9. Vuelve a la pestaña **Conversation**.
10. Si hay flujos de trabajo pendientes de aprobación, selecciona **Approve and run workflows**.

    ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

11. Espera a que terminen los flujos de trabajo. Si todo va bien, deberían superarse.

> [!TIP]
> ¿Quieres una segunda opinión sobre el trabajo de accesibilidad? Menciona a `@copilot` en un comentario de la PR y pídele algo como «revisa esta PR para encontrar otros problemas de WCAG» o «sugiere mejoras en la navegación con el teclado». Copilot iniciará una sesión para atender el comentario.

## Ejercicio opcional: seguir explorando en local

Trabajar de forma iterativa con un agente en el IDE es una habilidad que solo se desarrolla con la práctica. Algunas ideas para las próximas sesiones desde VS Code:

- Añadir un formulario para indicar interés en un juego en la página de detalles.
- Implementar paginación en la página de la lista de juegos.
- Añadir validación de entradas y gestión de errores a los métodos auxiliares de acceso a datos en `src/lib/`.
- Ampliar el alcance del agente de accesibilidad; por ejemplo, revisar el orden del foco del teclado en todo el sitio.

## Resumen

¡Enhorabuena! Has completado el recorrido de VS Code. En este laboratorio:

- **Has utilizado Playwright MCP para probar manualmente la función.** Has añadido el servidor Playwright MCP y has dejado que Copilot controlara un navegador para verificar el filtrado antes de abrir una solicitud de incorporación de cambios.
- **Has dirigido el modo de agente para coordinar cambios en varias capas.** En una sesión has añadido una función de filtrado que afecta al cliente, al servidor y a las pruebas.
- **Has utilizado un agente personalizado.** Has seleccionado en el selector de agentes el agente personalizado de accesibilidad y has observado cómo implementaba el modo de alto contraste siguiendo las directrices del repositorio.
- **Has gestionado y dirigido una sesión de agente.** Has revisado los cambios propuestos en línea, aceptado los que querías y ampliado la sesión con una indicación de seguimiento para el modo claro.
- **Has cerrado el ciclo con una solicitud de incorporación de cambios.** Has publicado el trabajo local y lo has revisado de principio a fin, como lo haría tu equipo.

## Revisión y siguientes pasos

Aquí termina el recorrido obligatorio de VS Code. Puedes detenerte aquí: has completado el taller.

Si quieres ampliar tu perspectiva sobre las capacidades de agente de Copilot, los otros recorridos incluyen situaciones relacionadas en diferentes entornos:

- 💻 **[Recorrido de CLI](../../cli/)**: entrega desde el terminal dos cambios revisados con los modos Plan y Autopilot, aptitudes, un agente de QA personalizado, Playwright MCP, Agent Merge y traspasos con contexto.
- ☁️ **[Recorrido del agente en la nube](../../cloud/)**: céntrate en asignar incidencias al agente en la nube, supervisar sesiones desde la página de agentes e iterar de forma asíncrona sobre las solicitudes de incorporación de cambios.

También puedes seguir desarrollando lo que has empezado aquí. [awesome-copilot][awesome-copilot] es una excelente fuente de archivos de instrucciones, agentes personalizados y aptitudes que puedes adaptar a tus proyectos.

Como ampliación opcional, [Opcional: Incorporar Foundry][exercise-7] utiliza VS Code y Microsoft Foundry Toolkit para preparar un modelo, implementar Backer Concierge y conectarlo al sitio.

## Recursos

- [GitHub Copilot][github-copilot]
- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Uso del modo de agente][agent-mode]

---

| [← Lección anterior: Gestión de agentes][previous-lesson] |
|:--|

[previous-lesson]: ../5-managing-agents/
[exercise-4]: ../4-custom-agents/
[exercise-5]: ../5-managing-agents/
[exercise-7]: ../7-foundry-toolkit/
[github-copilot]: https://github.com/features/copilot
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
[awesome-copilot]: https://github.com/github/awesome-copilot
