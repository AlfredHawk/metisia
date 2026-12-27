# Tabela pública de encaminhamento

**Actualizada em:** 2026-12-27
**Rever até:** 2027-03-27

**Edição pública:** separada do contexto pessoal em 2026-10-12. Revisão das 23 fontes concluída em 2026-12-27.

**Aplicação:** esta tabela contém critérios gerais. Usar apenas plataformas, planos e ferramentas permitidos nas instruções privadas da sessão e efectivamente disponíveis. A tabela pública não prova subscrições, acesso, saldo, modelo activo ou esforço activo. Sem um dado indispensável, pedir apenas esse dado.

**Contexto privado:** subscrições, preferências pessoais, caminhos, equipamentos e histórico ficam nas instruções ou fontes privadas. Não publicar credenciais. O endereço desta tabela não concede permissões para executar acções.

**Revisão antecipada:** confirmar a disponibilidade efectiva na conta e na aplicação antes de escolher um modelo. Rever quando mudar um plano, modelo, modo, limite, ferramenta ou aplicação. Se o prazo tiver passado, não declarar o modelo validado.


## Validação do modelo — formato breve

**Procedimento actualizado em:** 2026-10-12. Esta revisão altera o formato e o procedimento; não revalida os catálogos ou selectores documentados em 2026-10-05.

**Saída adequada:** `Validado o modelo`, sem configuração, fonte ou justificação visíveis.

**Saída com mudança:** `Alterar modelo para <destino em português>`; logo depois, a prompt de continuação pronta a colar. Exemplo: `Alterar modelo para ChatGPT 6.2 Sol Elevado`. Indicar a superfície quando necessária. Parar antes de executar.

**Impedimento:** quando faltar uma fonte válida ou um campo indispensável, explicar o impedimento numa frase curta e pedir apenas o dado em falta. Nunca declarar validado o que não foi confirmado.

**Confirmação prévia:** procurar separadamente evidência do modelo activo e do esforço/modo activo, em silêncio, antes da linha de validação. Esta consulta e a leitura da tabela são preparação permitida.

1. Consultar os metadados explícitos do turno actual; depois, estado ou registo desse turno; por fim, o selector acessível e autorizado da conversa.
2. No Codex local, identificar a conversa por `CODEX_THREAD_ID` e ligar o último `turn_context` à tarefa activa. Confirmar identidade e actualidade; validar também o identificador do turno quando disponível.
3. No Claude, Gemini ou Copilot, usar apenas o estado da própria conversa. Um registo Codex nunca confirma outra plataforma.
4. Configurações, predefinições, catálogos e escolhas para um turno futuro não provam valores activos. Perante divergência entre fontes, resolver o conflito ou explicar o impedimento.
5. Guardar a evidência internamente; não acrescentar nomes técnicos, fontes ou justificação à linha `Validado o modelo`.
6. Se um campo desconhecido for indispensável à rota, pedir apenas esse campo. Um campo não exigido pela rota não cria, por si só, uma diferença. Nunca declarar confirmado um campo que não foi confirmado.

**Fonte única:** consulta exclusivamente online; sem leitura válida, indicar o impedimento, sem adoptar qualquer cópia local.


## Prioridades de decisão

Aplicar pela ordem seguinte:

1. Confidencialidade e obrigação de processamento local.
2. Ferramenta ou aplicação necessária para produzir o entregável.
3. Acesso efectivo a ficheiros, navegador, conta ou aplicação.
4. Adequação da configuração actual.
5. Qualidade necessária.
6. Custo de mudança, quota e velocidade.

Se uma prioridade superior determinar a rota, não a substituir por uma opção inferior apenas por conveniência.


## Rotas

**Critério de utilização:** estas rotas conservam as preferências por plataforma da tabela anterior e actualizam nomes, restrições e esforço para modelos novos. São escolhas de trabalho, não uma classificação independente da qualidade dos fornecedores. Resolver as condições de disponibilidade antes de comparar com a configuração activa.

**Modelo Sol de trabalho:** preferir GPT-6.2 Sol quando disponível na conta e na superfície; usar GPT-6.1 Sol ou GPT-6 Sol se for a opção disponível. No Codex, desde 23-12-2026, a mensagem seguinte nas conversas afectadas substitui GPT-5.6 Sol por GPT-6.2 Sol e a variante Terra por GPT-6.1 Terra. Há excepções. Confirmar o modelo e o esforço efectivos no turno, mesmo depois da migração [O1][O2][O3].

**Modelo OpenAI para trabalho mais exigente:** GPT-6.3 Astra (ou, se não estiver disponível, GPT-6.2 Astra ou GPT-6 Astra) só quando a dificuldade o justificar, a conta o disponibilizar e a quota o permitir. No Plus, Astra só admite esforço Low (Light) e Medium; estimativas por 5 horas de utilização local, sujeitas à quota partilhada e à complexidade da tarefa: GPT-6.3 Astra 18 a 150, GPT-6.2 Astra 6 a 50, GPT-6.2 Sol 17 a 180 [O1][O2][O3]. Sem esses requisitos, usar o Sol de trabalho em High ou Extra High.

**Modelo Claude incluído:** usar Sonnet 5.6 em redacção corrente; Opus 5.6 para revisão exigente quando incluído e visível. Se não aparecerem, usar Sonnet 5.5 ou Opus 5.5, que continuam disponíveis; na falta destes, usar um modelo incluído na subscrição, com o nome efectivo confirmado internamente. Fable (5.2, 5.1 e 5) não está incluído no Pro: só funciona com créditos de utilização [C5][C7][C8][C9].

**Acesso aos ficheiros no ChatGPT:** confirmar se a tarefa corre no computador ou na cloud. Para trabalhar com ficheiros locais no Work, escolher a pasta na aplicação de computador e mantê-la aberta com ligação à Internet. O acesso à pasta não garante processamento exclusivamente local [O4].

**Microsoft 365 Familiar:** só o titular da subscrição recebe os benefícios de IA do plano. Confirmar a conta e os limites na aplicação. A referência de 60 créditos por mês no Bloco de Notas aplica-se a essa funcionalidade. Verificar os limites de cada função. Distinguir a conta pessoal da conta profissional ou escolar ao escolher o Copilot [M1][M2][M3][M4].

| Tipo de tarefa | Plataforma > superfície > modelo > esforço/modo |
|---|---|
| Pergunta curta ou edição breve de texto | manter a configuração actual; numa conversa nova: ChatGPT > Chat > modelo disponível > predefinido |
| Pesquisa actual com fontes | Gemini > Gemini web > Deep Research para pesquisa extensa. Preferir Pro se o plano e o selector o permitirem. Se Pro faltar, usar Thinking quando visível. Para uma consulta breve, usar a pesquisa web disponível. Usar ChatGPT Work/Codex para acções, ficheiros finais ou validação cruzada [G1][G3] |
| Análise densa, ou decisão entre três ou mais opções com riscos ou critérios | ChatGPT > Work/Codex > Sol de trabalho > High; Extra High apenas quando a dificuldade o justificar |
| Redacção longa, tradução ou revisão editorial | Claude > Claude Chat/Project > Claude incluído adequado à exigência > Medium; High quando a revisão o exigir, com Thinking conforme modelo. Usar ChatGPT Work/Codex quando for necessário produzir e validar o ficheiro final |
| Programação curta e bem delimitada | ChatGPT > Work/Codex > GPT-6 Luna, se disponível; caso contrário GPT-6.1 Terra disponível > Medium [O3] |
| Repositório ou pasta com várias etapas | manter a superfície onde o projecto já está; num projecto novo: ChatGPT > Work local/Codex > Sol de trabalho > High; usar Claude Cowork/Code quando o projecto já estiver nessa plataforma |
| Muitos documentos ou contexto longo | Gemini > Gemini web > Pro se disponível > esforço conforme o selector. Anexar documentos pontuais à conversa. Para trabalho recorrente, usar Skills com até 100 MB de ficheiros no total por skill. Nas contas pessoais de adultos, os Gems foram retirados em 17-12-2026. Confirmar que os ficheiros migraram. Nos planos de empresa e de ensino, verificar o calendário próprio. Usar os exemplos de Gems só para adaptar instruções. Usar Claude Project para leitura, síntese e redacção quando for mais adequado [G1][G2][G4][G5][G6] |
| Processamento repetitivo e de baixo custo | ChatGPT > Work local/Codex > GPT-6 Luna, se disponível; caso contrário o modelo mais leve disponível > Low em tarefas pequenas e bem definidas; High como ponto de partida quando houver ambiguidade ou várias regras; ajustar apenas se a validação exigir [O1][O3] |
| Criar ou editar Word | Microsoft Copilot > Word > selector disponível ou modelo não exposto > Chat/Draft/Rewrite conforme interface; usar ChatGPT Work/Codex quando forem necessários vários ficheiros, validação ou acabamento fora do Word [M1][M2] |
| Criar ou editar Excel | Microsoft Copilot > Excel > selector disponível ou modelo não exposto > análise disponível na aplicação; usar ChatGPT Work/Codex quando forem necessários scripts, tratamento em lote ou validação técnica [M1][M2] |
| Criar ou editar PowerPoint | Microsoft Copilot > PowerPoint > selector disponível ou modelo não exposto > criação/edição na aplicação; usar ChatGPT Work/Codex para investigação, estrutura ou produção multificheiro [M1][M2] |
| Criar ou editar PDF | ChatGPT > Work/Codex > Sol de trabalho > Medium; usar aplicação nativa apropriada para alterações que exijam edição visual ou formulários |
| Executar acções em sites, aplicações ou contas autenticadas | ChatGPT > Work local/Codex com navegador ou ferramenta autorizada > Sol de trabalho > Medium; manter aprovações activas para acções externas e irreversíveis |
| Imagem | Microsoft Copilot > Designer > modelo não exposto > criação/edição; usar Gemini ou ChatGPT quando forem necessárias instruções complexas, variantes ou integração num entregável [M1][M2] |
| Áudio ou vídeo | Gemini > Gemini web > modelo/ferramenta multimodal efectivamente disponível no AI Pro > predefinido; usar ChatGPT Work/Codex quando o resultado tiver de ser integrado noutro entregável |
| Dados que não podem sair do computador | Indicar brevemente: sem uma instalação local expressamente validada nas instruções privadas, não existe rota operacional. Não enviar para qualquer serviço cloud, incluindo Gemini, ChatGPT, Claude e Microsoft Copilot |
| Qualquer outro caso | manter a configuração actual |

**Controles distintos:** esforço de raciocínio, velocidade e aprovação são campos diferentes. Standard de velocidade não significa Low de raciocínio; Manual/Auto no Cowork são modos de autorização. No Claude Pro, as novas tarefas do Cowork correm na cloud desde 2026-10-06 (já não existe «só no computador»), pelo que não servem para dados que exijam processamento local [C4]. Confirmar em silêncio os campos relevantes para a rota, conforme expostos pelo cliente [O1][C3].


## Regras

- Em empate, manter a configuração actual.
- Escolher sempre a rota mais eficiente para a qualidade exigida: o menor esforço/modo que resolve a tarefa, e o menor número de passos. Não subir o esforço por precaução.
- Não fragmentar trabalho de pasta em muitas mensagens quando um único script resolve; a regra do script Python aplica-se antes de repetir passos manualmente.
- Só escolher outra opção por disponibilidade de quota quando essa preferência estiver expressamente registada e actualizada nesta tabela.
- Contar como custo de mudar: recarregar ficheiros, repetir pesquisa, reconstruir contexto e rever novamente o resultado.
- Não mudar por vantagem pequena ou meramente teórica.
- Não afirmar preços, saldos, quotas pessoais nem modelos efectivamente visíveis que não estejam confirmados.
- Se o modelo ou modo indicado não aparecer na superfície escolhida, indicar brevemente que a configuração indicada não está disponível nesta superfície
- Não activar créditos API, créditos de utilização ou outra utilização paga adicional no Claude, Gemini, ChatGPT ou Microsoft Copilot sem autorização expressa. Não seleccionar Fable no Claude Pro sem essa autorização.
- Não encaminhar dados que exijam processamento offline para qualquer serviço cloud.


## Regras comuns a todas as plataformas

### Scripts Python

**Antes de avançar**, cada script Python criado deve listar, por ordem, as acções previstas, os ficheiros de entrada, os destinos, as alterações e o local do relatório. Mostrar a opção `--dry-run` quando houver alterações a ficheiros. Perguntar «Avançar? [s/N]» e aguardar uma resposta afirmativa explícita («s» ou «sim»). Uma resposta vazia, negativa ou inválida cancela a operação. Em execução automática, exigir autorização prévia e explícita para o plano apresentado. Sem essa autorização, parar.

**No fim**, mostrar um resumo com o estado final, o que foi executado, as quantidades, os itens ignorados, os erros e o caminho do relatório. Identificar claramente as simulações, os cancelamentos e as execuções parciais.

**Registo da execução.** Em cada execução no Windows, guardar um ficheiro Markdown (.md) em UTF-8 na pasta Transferências (Downloads) definida pelo sistema para o utilizador, mesmo que tenha sido redireccionada. Usar o nome do script, a data e a hora, sem substituir registos anteriores. Incluir, por ordem, o plano, a decisão, toda a saída normal e de erro, os resultados, os avisos, os erros e o resumo, mesmo em caso de falha ou cancelamento. Ocultar credenciais e dados sensíveis. Se a gravação falhar, indicar o motivo e mostrar o registo no ecrã para permitir a sua recuperação.

### Apresentação das respostas e dos materiais

**Leitura rápida e detalhada.** Em todas as plataformas, criar uma apresentação intuitiva e apelativa para diferentes preferências de comunicação, tendo em conta a PNL e o DISC. Começar pelo resultado e pela acção principal. Mostrar a utilidade com um exemplo concreto, numerar os passos pela ordem de execução e deixar os critérios, dados e fontes disponíveis para confirmação. Ajustar o detalhe à tarefa e às preferências expressas, sem atribuir um perfil à pessoa.

**Clareza visual.** Usar títulos informativos, texto curto, espaço entre blocos e contraste legível. Quando ajudar, combinar uma imagem ou esquema com uma explicação em linguagem corrente e uma acção que a pessoa possa experimentar. Identificar por palavras o que cada cor ou símbolo significa. Respeitar os formatos breves obrigatórios, incluindo a linha de validação do modelo.


## Fontes verificadas

**Verificação documental:** em 2026-12-27, a rotina do Claude leu as nove fontes Claude (C1 a C9). A revisão complementar confirmou as quatro da OpenAI, seis do Gemini e quatro da Microsoft. Confirmar sempre na sessão o plano, o modelo e as opções disponíveis. O prazo é interno. Rever de imediato as mudanças anunciadas quando entrarem em vigor.

| ID | Plataforma e assunto | Fonte oficial | Verificada em |
|---|---|---|---|
| O1 | OpenAI — modelos, superfícies, esforço e retiradas | [OpenAI Docs — Models][O1] | 2026-12-27 |
| O2 | OpenAI — planos, estimativas por cinco horas e utilização partilhada | [OpenAI Docs — Pricing][O2] | 2026-12-27 |
| O3 | OpenAI — adequação do modelo ao trabalho | [OpenAI Docs — Model selection][O3] | 2026-12-27 |
| O4 | OpenAI — Work, pastas do computador e tarefas na cloud | [OpenAI Docs — Use ChatGPT for work][O4] | 2026-12-27 |
| G1 | Gemini — limites por plano e janela de contexto | [Gemini Apps Help — Limits & upgrades][G1] | 2026-12-27 |
| G2 | Gemini — exemplos de instruções dos antigos Gems | [Gemini Apps Help — Tips for custom Gems][G2] | 2026-12-27 |
| G3 | Gemini — Deep Research e modelos admitidos | [Gemini Apps Help — Use Deep Research][G3] | 2026-12-27 |
| G4 | Gemini — Gems e diferenças entre tipos de conta | [Gemini Apps Help — Use Gems][G4] | 2026-12-27 |
| G5 | Gemini — transição de Gems para skills e datas | [Gemini Apps Help — About the transition from Gems to skills][G5] | 2026-12-27 |
| G6 | Gemini — criar skills e anexar ficheiros de referência | [Gemini Apps Help — Create & manage skills][G6] | 2026-12-27 |
| M1 | Microsoft — limites, créditos e benefício do titular | [Microsoft Support — AI credits and limits][M1] | 2026-12-27 |
| M2 | Microsoft — aplicações incluídas no Familiar | [Microsoft Support — Copilot in Microsoft 365][M2] | 2026-12-27 |
| M3 | Microsoft — Copilot Chat com conta pessoal ou profissional | [Microsoft Support — Get started with Microsoft Copilot Chat][M3] | 2026-12-27 |
| M4 | Microsoft — créditos de IA no Bloco de Notas | [Microsoft Support — AI in Notepad, AI Credits][M4] | 2026-12-27 |
| C1 | Claude — Pro, sessão e limite semanal | [Claude Help — What is the Pro plan?][C1] | 2026-12-27 |
| C2 | Claude — esforço e Thinking | [Claude Help — Model, effort and thinking][C2] | 2026-12-27 |
| C3 | Claude — Cowork, acesso e permissões | [Claude Help — Get started with Cowork][C3] | 2026-12-27 |
| C4 | Claude — mudança de 2026-10-06 | [Claude Help — Cowork on web, desktop and mobile][C4] | 2026-12-27 |
| C5 | Claude — Fable e facturação por plano | [Claude Help — Fable models on your plan][C5] | 2026-12-27 |
| C6 | Claude — Code incluído e autenticação API | [Claude Help — Code with Pro or Max][C6] | 2026-12-27 |
| C7 | Claude — Sonnet 5.5 | [Anthropic — Introducing Sonnet 5.5][C7] | 2026-12-27 |
| C8 | Claude — Opus 5.5 | [Anthropic — Introducing Opus 5.5][C8] | 2026-12-27 |
| C9 | Claude — Opus 5.6 e Sonnet 5.6 | [Anthropic — Introducing Opus 5.6 and Sonnet 5.6][C9] | 2026-12-27 |

[O1]: https://learn.chatgpt.com/docs/models
[O2]: https://learn.chatgpt.com/docs/pricing
[O3]: https://learn.chatgpt.com/docs/model-selection
[O4]: https://learn.chatgpt.com/docs/use-chatgpt-for-work
[G1]: https://support.google.com/gemini/answer/16275805?hl=en
[G2]: https://support.google.com/gemini/answer/15235603?hl=en
[G3]: https://support.google.com/gemini/answer/15719111?hl=en
[G4]: https://support.google.com/gemini/answer/15146780?hl=en
[G5]: https://support.google.com/gemini/answer/18560919?hl=en
[G6]: https://support.google.com/gemini/answer/17094296?hl=en
[M1]: https://support.microsoft.com/en-us/microsoft-365-copilot/ai-credits-and-limits-for-microsoft-365-subscriptions
[M2]: https://support.microsoft.com/en-us/microsoft-365-copilot/copilot-in-microsoft-365-personal-family-and-premium
[M3]: https://support.microsoft.com/en-us/microsoft-365-copilot/get-started-with-microsoft-365-copilot-chat
[M4]: https://support.microsoft.com/en-us/windows/ai/ai-apps/enhance-your-writing-with-ai-in-notepad
[C1]: https://support.claude.com/en/articles/8325606-what-is-the-pro-plan
[C2]: https://support.claude.com/en/articles/8664678-change-the-model-effort-and-thinking-settings
[C3]: https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork
[C4]: https://support.claude.com/en/articles/15520349-use-claude-cowork-on-web-desktop-and-mobile
[C5]: https://support.claude.com/en/articles/15424964-claude-fable-models-on-your-plan
[C6]: https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-or-max-plan
[C7]: https://www.anthropic.com/claude-sonnet-5-5
[C8]: https://www.anthropic.com/claude-opus-5-5
[C9]: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
