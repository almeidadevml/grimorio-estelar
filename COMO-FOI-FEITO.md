# Como foi feito — desenvolvimento com agentes de IA

Construí o [Grimório Estelar](./README.md) com o Claude Code trabalhando em sessões especializadas. Eu defino a visão e aprovo as entregas. Uma sessão coordenadora transforma as decisões em etapas e distribui o trabalho.

## Como trabalho com IA

```mermaid
flowchart TD
    L[Lucas · visão, regras e aprovação] -->|Aprovo artes e mudanças importantes| C[Coordenador · Claude Code]
    C --> N[Núcleo · dados e regras]
    C --> M[Mundo · mapa no Studio]
    C --> I[Interface · menus e HUD]
    C --> B[Combate · luta e inimigos]
    C --> A[Animações · golpes e efeitos]
    N & M & I & B & A --> V[Roblox Studio via MCP · Git · TestRunner]
```

## O time

| Agente | Responsabilidades |
| --- | --- |
| Coordenador | Roteiro, briefings, revisão, controle de uso e decisões do dia a dia |
| Núcleo | Dados, perfil, salvamento, progressão, loja, cofre e mapa destrutível |
| Mundo | Mapa, vila, santuário e NPCs construídos no Studio por meio do MCP |
| Interface | Menus, HUD, loja, livro e personalização |
| Combate | Serviço de combate, hitbox, entradas do jogador e inimigos |
| Animações | Golpes, armas e efeitos |

## O ciclo de cada etapa

1. **Definição do escopo.** Discuto a ideia com a sessão coordenadora até decidir o que entra na etapa.
2. **Design e planejamento.** O documento de design fica em `docs/design/`. O plano de implementação, em `docs/planos/`, lista tarefas, arquivos afetados, testes e critérios de conclusão.
3. **Contratos entre agentes.** Em `docs/contratos/`, registro as funções, os eventos e os formatos de dados que o Núcleo disponibiliza e que a Interface e o Mundo consomem. Isso permite desenvolver partes do jogo em paralelo.
4. **Execução com TDD.** O agente escreve um teste que falha, implementa a mudança, roda o TestRunner no Studio pelo MCP e faz o commit após os testes passarem.
5. **Revisão.** A sessão coordenadora confere o diff e as capturas de tela. Mudanças grandes no mapa passam pela minha aprovação visual.

## Regras dos briefings

- Trabalhar com até dois agentes simultâneos, com responsabilidades distintas. Por exemplo, um trabalha nos scripts e outro no `Workspace` do Roblox Studio.
- Usar modelos e materiais coerentes com a direção visual do jogo.
- Criar nomes e artes próprios. Usar outros jogos como referência de ideias e mecânicas.
- Validar as ações do jogador no servidor.
- Aplicar regras de conteúdo a tudo que for gerado por IA.
- Salvar o trabalho e fazer um commit ao final de cada bloco, com uma nota das pendências.

## Controle de uso

Um agendamento verifica o consumo a cada dez minutos. Se o uso ultrapassar 85% do limite, os agentes encerram o bloco em um ponto seguro. Eles salvam o projeto no Studio, registram as alterações em um commit e anotam as pendências em `docs/notes/`. Isso facilita a retomada quando uma sessão é interrompida.

## Ferramentas e skills de IA

| Ferramenta | Tipo | Como usei |
| --- | --- | --- |
| Claude Code | Agente de código | Coordenação, sessões paralelas, revisão e Git. |
| MCP do Roblox Studio | Integração com o Studio | Executar Luau, construir o mapa, salvar o projeto, rodar testes e capturar imagens. |
| Claude in Chrome e navegador integrado | Automação de navegador | Pesquisar, consultar referências e gerar artes no ChatGPT. |
| Computer use | Controle do desktop | Trabalhar em aplicativos sem integração própria. |
| ForgeGUI | MCP de recursos visuais | Criar telas, ícones e miniaturas. |
| Agent Reach | CLI e skill | Transcrever vídeos de referência para o estilo do mapa. |
| ChatGPT e FLUX.1 via API Gradio | Geração de imagem | Criar artes conceituais e referências de detalhe. |
| Python (PIL) e PowerShell | Scripts | Montar folhas de contato, salvar imagens e automatizar etapas. |

**Skills de processo (Superpowers).** `brainstorming`, `writing-plans`, `subagent-driven-development`, `dispatching-parallel-agents`, `test-driven-development`, `systematic-debugging`, `verification-before-completion` e `requesting-code-review`.

**Skills de engenharia.** `architecture`, `planning`, `clean-code`, `refactoring`, `unit-testing`, `performance-optimization`, `security-audit` e `documentation`. Também usei `/code-review`, `/security-review` e o modo Ponytail para manter as mudanças pequenas e completas.

## Decisões de engenharia

- **Injeção de dependência.** O perfil recebe o armazenamento por parâmetro. Em produção, usa o DataStore do Roblox. Em testes, usa memória. O limitador de requisições recebe o relógio da mesma forma.
- **Tipagem estrita.** Os arquivos Luau usam `--!strict`.
- **Persistência versionada.** O perfil tem versão e migração, verificadas com o armazenamento em memória.
- **Restauração do cenário.** O sistema registra o estado das peças afetadas e as recoloca na posição original após 60 segundos, sem criar cópias.

## Processo de arte com IA

1. Gerei artes conceituais em vista aérea para 12 locais do mapa e aprovei a direção visual.
2. Anexo as artes aprovadas aos pedidos seguintes e especifico o estilo 3D de jogo para manter a consistência visual.
3. Quando os créditos acabam ou a qualidade cai, testo alternativas e comparo os resultados antes de trocar de gerador.
4. Peço referências de detalhe para cada local, como vista do chão, interiores em corte, catálogo de objetos e relevo. O agente Mundo usa essas referências para construir no Studio.

5. Automatizei a coleta de imagens. Um controle na página copiava a imagem para a área de transferência, e um script PowerShell salvava o arquivo e gerava uma prévia.

Quando o modelo omitia um ajuste, eu retomava o pedido anterior em um prompt curto e específico.

## Lições aprendidas

- **Definir regras para o conteúdo gerado.** Uma imagem usada como referência para modelar um balcão incluía garrafas, e a moderação do Roblox emitiu um aviso. Passei a incluir regras explícitas de conteúdo nos briefings e transformei a taverna em estalagem.
- **Salvar cedo e registrar pendências.** Quando o Studio fechou de repente, recuperei o trabalho salvo e usei a nota da etapa para refazer o restante.
- **Injetar dependências para facilitar os testes.** Relógio, armazenamento e busca no mundo entram por parâmetro. Com isso, os 170 testes rodam em segundos, em modo de edição e sem internet.
- **Delimitar as áreas de trabalho.** Separar scripts e mapa, com contratos escritos, ajuda dois agentes a trabalhar no mesmo Studio com menos conflitos.
- **Manter a aprovação humana.** Eu aprovei as artes e as mudanças importantes e revisei o resultado antes de seguir para a próxima etapa.
