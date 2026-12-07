# Grimório Estelar

Grimório Estelar é um RPG de ação com estética de anime e manhwa, desenvolvido no Roblox Studio com apoio de agentes de IA. O poder de cada jogador vive em um livro que vai sendo escrito pelo jeito dele de jogar.

Uma sessão coordenadora do Claude Code distribui o trabalho entre cinco agentes especializados. Eles escrevem código em Luau, executam testes e constroem o mapa por meio do MCP do Roblox Studio. Eu defino a visão do projeto e aprovo as entregas.

[Veja como o projeto foi feito](./COMO-FOI-FEITO.md).

Este repositório reúne a documentação pública do projeto. O código-fonte e os arquivos do Roblox Studio são privados.

## Competências demonstradas

| Competência | Como apliquei no projeto |
| --- | --- |
| Desenvolvimento assistido por IA | Coordenei cinco agentes especializados com Claude Code, defini o escopo e os critérios de aceite e revisei as entregas. |
| Integração de ferramentas com MCP | Usei a integração com o Roblox Studio para executar testes e construir o mapa com os agentes. |
| Arquitetura e lógica de programação | Defini a separação entre dados, regras, rede e interface. O servidor valida as ações e calcula os resultados do combate. |
| Persistência de dados | Usei DataStore para salvar perfis e armazenamento em memória para testar salvamento e migração. |
| TDD e revisão de código | Estruturei o fluxo de teste, implementação e revisão. O TestRunner registrou 170 testes passando em 24 suítes. |
| Planejamento e versionamento | Dividi o trabalho em etapas, defini contratos entre agentes e acompanhei as entregas com Git. |
| Engenharia de prompts e arte generativa | Usei referências visuais aprovadas nos prompts para manter a consistência das artes do mapa. |

## Em números

| Indicador | Resultado |
| --- | --- |
| Período | 24/11 a 04/12/2026 |
| Código | 120 arquivos Luau, cerca de 22,6 mil linhas, com `--!strict` |
| Testes | 24 suítes, 170 testes passando no TestRunner do projeto |
| Agentes | 5 sessões especializadas e 1 coordenadora |
| Commits | 111 no repositório de trabalho |

## Desenvolvimento e arquitetura

- **Orquestração de agentes.** A sessão coordenadora divide o trabalho em etapas, escreve os briefings, define contratos entre os agentes e revisa as entregas. O fluxo permite até dois agentes em paralelo e prevê uma parada segura ao ultrapassar 85% do limite de uso.
- **Planejamento por etapa.** Cada etapa tem um documento de design e um plano com tarefas, arquivos afetados, testes e critérios de conclusão.
- **Separação de camadas.** Os módulos de dados guardam as tabelas do jogo. O núcleo contém as regras de negócio. Os scripts de rede validam e limitam as solicitações. A interface apresenta o estado recebido do servidor.
- **Servidor autoritativo.** O cliente solicita ações. O servidor calcula dano, tempos de recarga, compras e progresso. As solicitações passam por um limite por jogador.
- **Persistência testável.** `PlayerData.luau` recebe o armazenamento por injeção de dependência. Em produção, usa o DataStore do Roblox. Nos testes, usa armazenamento em memória para validar salvamento e migração de perfis sem internet.
- **Desenvolvimento orientado a testes (TDD).** O TestRunner executa as suítes `*.spec.luau` dentro do Studio.
- **Arte conceitual com IA.** As artes aprovadas servem de referência para gerar vistas do chão, interiores, catálogos de objetos e estudos de relevo. O agente Mundo usa esse material para construir o mapa no Studio.

## Estado do projeto

O jogo está em desenvolvimento. O núcleo de dados e o combate já têm testes automatizados. O projeto inclui sistemas de combo, esquiva, bloqueio, progressão, maestria, loja, cofre e missões.

O sistema de destruição e restauração do cenário está implementado. Construções atingidas voltam à posição original após 60 segundos. A construção do mapa segue a partir das artes conceituais, com áreas como a vila inicial, a ponte e o santuário.

## Estrutura do projeto no Roblox Studio

```text
src/
  ReplicatedStorage/Shared/        Configurações, curva de XP e atributos
  ReplicatedStorage/Shared/Data/   Dados do jogo (17 tabelas)
  ServerScriptService/Core/        Perfil, progressão, loja, cofre e missões
  ServerScriptService/Combat/      Combate, hitbox e estado do jogador
  ServerScriptService/World/       Sistema de destruição do cenário
  ServerScriptService/Tests/       TestRunner e 24 suítes *.spec.luau
  StarterPlayer/.../UI/            Menus, HUD, loja, livro e personalização

docs/
  design/                         Game design e guia de estilo do mapa
  planos/                         Planos de implementação por etapa
  contratos/                      Interfaces e formatos usados pelos agentes
```

## Como os testes foram executados

Durante o desenvolvimento, executei as suítes pelo TestRunner do projeto, na barra de comandos do Roblox Studio em modo de edição. O comando abaixo registra como os testes foram executados na cópia privada do jogo.

```lua
return require(game.ServerScriptService.Tests.TestRunner).run()
```

Resultado registrado no projeto: `170 passed, 0 failed`.

## Ferramentas

Claude Code, MCP do Roblox Studio, Luau com `--!strict`, Git, ChatGPT para arte conceitual e ForgeGUI para recursos visuais.

## English summary

Grimório Estelar is an anime- and manhwa-inspired action RPG built in Roblox Studio through AI-assisted development. A coordinating Claude Code session plans each stage and reviews the output of five specialized agents working on the world, core systems, UI, combat, and animation. The project uses strictly typed Luau, a server-authoritative architecture, and dependency-injected storage for offline persistence tests. Its Studio test runner recorded 170 passing tests across 24 suites. The map is built through the Roblox Studio MCP using AI-generated concept art as reference.

See [how the project was built](./COMO-FOI-FEITO.md) for the development workflow.
