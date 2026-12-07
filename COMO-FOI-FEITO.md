# Como foi feito — desenvolvimento com agentes de IA

Construí o [Grimório Estelar](./README.md) com o Claude Code trabalhando em sessões especializadas. Eu defino a visão e aprovo as entregas. Uma sessão coordenadora transforma as decisões em etapas e distribui o trabalho.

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

## Processo de arte com IA

1. Gero uma arte conceitual em vista aérea para cada local e aprovo a direção visual.
2. Anexo as artes aprovadas como referência nos pedidos seguintes para manter a consistência visual.
3. Quando os créditos acabam ou a qualidade cai, testo alternativas e comparo os resultados antes de trocar de gerador.
4. Peço referências de detalhe para cada local, como vista do chão, interiores em corte, catálogo de objetos e relevo. O agente Mundo usa essas referências para construir no Studio.

## Lições aprendidas

- **Definir regras para o conteúdo gerado.** Uma imagem usada como referência para modelar um balcão incluía garrafas, e a moderação do Roblox emitiu um aviso. Passei a incluir regras explícitas de conteúdo nos briefings e transformei a taverna em estalagem.
- **Salvar cedo e registrar pendências.** Quando o Studio fechou de repente, recuperei o trabalho salvo e usei a nota da etapa para refazer o restante.
- **Injetar dependências para facilitar os testes.** Relógio, armazenamento e busca no mundo entram por parâmetro. Com isso, os 170 testes rodam em segundos, em modo de edição e sem internet.
- **Delimitar as áreas de trabalho.** Separar scripts e mapa, com contratos escritos, ajuda dois agentes a trabalhar no mesmo Studio com menos conflitos.
- **Manter a aprovação humana.** Eu aprovei as artes e as mudanças importantes e revisei o resultado antes de seguir para a próxima etapa.
