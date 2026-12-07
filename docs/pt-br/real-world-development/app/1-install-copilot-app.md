---
title: "Lição 1 - Instalar o aplicativo GitHub Copilot"
description: "Instale o aplicativo GitHub Copilot, conecte o repositório criado a partir do modelo, conheça o espaço de trabalho e experimente um chat rápido."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

O **[aplicativo GitHub Copilot][about-copilot-app]** é um aplicativo para desktop voltado ao desenvolvimento orientado por agentes. Ele foi criado com base no GitHub Copilot CLI e se integra nativamente ao GitHub, para que seus repositórios, branches e pipelines de CI funcionem sem configuração adicional. O aplicativo foi projetado para fluxos de trabalho nos quais você orienta vários agentes em paralelo — cada um em seu próprio espaço de trabalho isolado —, em vez de fazer todo o trabalho por conta própria, além de automatizar tarefas repetitivas. Com o Node.js instalado e sua cópia do projeto pronta, o próximo passo é instalar o aplicativo e conectar esse repositório.

Nesta lição, você vai:

- instalar o aplicativo GitHub Copilot e entrar na sua conta;
- adicionar seu projeto ao aplicativo a partir do repositório do GitHub;
- conhecer o espaço de trabalho, incluindo o backlog criado pelo modelo;
- experimentar um chat rápido para saber mais sobre o próprio aplicativo.

## Cenário

Sua equipe está adotando agentes de IA para trabalhar em um backlog crescente. O aplicativo Copilot oferece um único lugar para orientar esse trabalho: selecionar issues, executar agentes, revisar alterações e fazer merge de pull requests. Nesta lição, você instalará e conectará o aplicativo e aprenderá a iniciar uma conversa sobre o projeto.

> [!NOTE]
> É necessário ter um plano elegível do Copilot: Copilot Free, Copilot Student ou qualquer plano pago (Pro, Pro+, Business ou Enterprise). Se você usa o Copilot Business ou o Copilot Enterprise, o administrador precisa manter habilitada a política **GitHub Copilot app**.

## Instale e configure o aplicativo GitHub Copilot

Como você pode imaginar, a primeira etapa para usar o aplicativo GitHub Copilot é instalá-lo. Há versões para Windows, macOS e Linux. Vamos instalar o aplicativo, autenticar sua conta e adicionar o repositório Tailspin Toys.

1. Em um navegador, abra a [página inicial do aplicativo GitHub Copilot][download-app].
2. Baixe o aplicativo para sua plataforma e instale-o seguindo as instruções da página.
3. Abra o aplicativo após a instalação.
4. Selecione **Sign in to GitHub** e siga as instruções para entrar com uma conta do GitHub.com ou do GHE.com. Se você usa o GitHub Enterprise Cloud com residência de dados, escolha **GitHub Enterprise Cloud** e informe o nome de host `*.ghe.com` quando solicitado.

   Se você usa o GitHub Enterprise Server, primeiro conclua a integração com sua conta na nuvem. Depois, abra **Settings**, selecione **Accounts**, selecione **Add account** e escolha **GitHub Enterprise Server**. Siga as instruções para autorizar o aplicativo no navegador, conforme o [guia de entrada no Enterprise Server][ghes-sign-in].

5. Se o processo de integração oferecer a seleção de repositórios, selecione o repositório Tailspin Toys que você criou a partir do modelo. Você também pode pular essa etapa e adicionar o projeto depois.
6. Escolha um tema quando solicitado e conclua a integração.
7. Procure seu repositório em **Sessions**, na barra lateral. Se ele já estiver listado, não é necessário adicioná-lo novamente.
8. Se o repositório ainda não estiver conectado, selecione **+** ao lado de **Sessions** para criar uma sessão e, em seguida, selecione **Add GitHub repository**. Use o proprietário e o nome do repositório anotados na lição de pré-requisitos.
9. Confirme se o repositório aparece na barra lateral. Neste layout, pastas de repositórios como `tailspin-toys` ficam agrupadas em **Sessions**, com as sessões individuais abaixo de cada repositório.

## Conheça o espaço de trabalho

Com o projeto conectado, conheça o espaço de trabalho. O aplicativo organiza tudo em algumas áreas na barra lateral:

- **New** — inicie uma nova sessão de chat com o Copilot.
- **Pull requests** — acesse seus pull requests pela integração nativa com o GitHub. Você pode navegar e filtrar PRs, verificar o status de CI e revisá-los sem sair do aplicativo.
- **Issues** — acesse suas issues da mesma maneira. Você pode navegar e filtrar issues e iniciar uma sessão a partir de uma issue.
- **Automations** — tarefas de agente salvas que são executadas em uma agenda ou sob demanda. Elas são ótimas para gerenciar listas de tarefas, manutenção regular do projeto ou outras atividades repetitivas. O resumo do workshop apresenta links para elas como próximo passo, não como outro exercício.
- **Customize** — adicione recursos ao aplicativo Copilot na forma de servidores MCP, plugins, skills e outros componentes. Você usará esta área para configurar o Playwright MCP.
- **Chats** — conversas leves para perguntas e brainstorming que não precisam de uma branch nem de um espaço de trabalho próprio. Esta seção aparece depois que você inicia seu primeiro chat. Se ela não estiver visível, selecione **+** ao lado de **Sessions** para iniciar o primeiro chat.
- **Sessions** — agrupa pastas de repositórios e suas sessões de agente. Selecione o nome de um repositório, como `tailspin-toys`, para abrir a exibição dele, ou selecione uma sessão abaixo do repositório para voltar à conversa. Cada sessão é executada em seu próprio espaço de trabalho isolado, permitindo executar várias sessões ao mesmo tempo sem conflito entre alterações. Você iniciará sua primeira sessão ao adicionar avaliações por estrelas.

Ao longo do workshop, você explorará o espaço de trabalho.

> [!TIP]
> Na dúvida, pergunte ao Copilot. Se não souber como fazer algo ou se algo é possível, pergunte ao Copilot. Ele ajudará a orientar você.

### Encontre o backlog criado pelo modelo

Provavelmente não existe projeto sem backlog, e a Tailspin Toys não é exceção. Vamos explorar o backlog criado quando você gerou sua cópia do repositório a partir do modelo.

1. Em **Sessions**, na barra lateral, selecione a pasta do repositório da Tailspin Toys, e não uma sessão individual abaixo dela. Em seguida, selecione **Issues** na navegação superior do repositório.
2. Encontre estas issues pelo título, em vez de presumir seus números:

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. Selecione uma issue para ler os detalhes. Cada issue também pode iniciar uma sessão de agente. Você começará pela issue de filtragem depois de concluir uma primeira alteração rápida.

> [!NOTE]
> As listas de **Issues** e **Pull requests** são filtradas automaticamente para mostrar apenas itens dos repositórios adicionados ao aplicativo Copilot. Para ver itens de trabalho de outros repositórios, adicione-os ao aplicativo.

## Experimente um chat rápido

Uma ótima maneira de se familiarizar com o aplicativo é usá-lo para aprender sobre o *próprio aplicativo* — e um **chat rápido** é a ferramenta ideal. Chats rápidos permitem fazer uma pergunta ou explorar ideias sem criar uma branch nem uma worktree. São perfeitos para perguntas rápidas e descartáveis, sem precisar de uma sessão.

1. Na barra lateral, selecione **+** ao lado de **Chats** para abrir um novo chat. Se **Chats** ainda não estiver visível, selecione **+** ao lado de **Sessions** para iniciar seu primeiro chat; **Chats** aparecerá depois.
2. Pergunte ao aplicativo como funcionam as próprias sessões:

   ```plaintext
   Como o aplicativo GitHub Copilot usa worktrees?
   ```

3. Leia a resposta na exibição da conversa. Você verá que cada sessão é executada em sua própria worktree Git isolada, o que permite executar vários agentes em paralelo sem conflito entre alterações. Você pode continuar a conversa ou iniciar um novo chat a qualquer momento.

## Resumo e próximos passos

Parabéns! Você instalou o aplicativo GitHub Copilot, conectou o projeto e explorou o espaço de trabalho. Você aprendeu a:

- instalar o aplicativo e entrar no GitHub;
- adicionar um projeto a partir do repositório do GitHub;
- conhecer o espaço de trabalho e encontrar o backlog criado em **Issues**;
- usar um chat rápido para fazer uma pergunta breve e descartável.

Em seguida, você [iniciará sua primeira sessão de agente][next-lesson] e a usará para exibir uma avaliação por estrelas nos cartões dos jogos.

## Recursos

- [Sobre o aplicativo GitHub Copilot][about-copilot-app]
- [Introdução ao aplicativo GitHub Copilot][getting-started]
- [Trabalhar com sessões de agente no aplicativo GitHub Copilot][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
