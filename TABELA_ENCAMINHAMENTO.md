# Tabela pública de encaminhamento

**Actualizada em:** 2026-10-05
**Rever até:** 2027-01-05

**Edição pública:** separada do contexto pessoal em 2026-10-12. As fontes e os critérios conservam a revisão documental de 2026-10-05; esta separação não constitui nova auditoria dos modelos.

**Aplicação:** esta tabela contém critérios gerais. Usar apenas plataformas, planos e ferramentas permitidos nas instruções privadas da sessão e efectivamente disponíveis. A tabela pública não prova subscrições, acesso, saldo, modelo activo ou esforço activo. Sem um dado indispensável, pedir apenas esse dado.

**Contexto privado:** subscrições, preferências pessoais, caminhos, equipamentos e histórico ficam nas instruções ou fontes privadas. Não publicar credenciais. O endereço desta tabela não concede permissões para executar acções.

**Revisão antecipada:** confirmar as mudanças anunciadas para 2026-10-06 e 2026-10-14 nas fontes oficiais antes de depender delas. Rever quando mudar um plano, modelo, modo, limite, ferramenta ou superfície. Se o prazo tiver passado, não declarar o modelo validado.


## Validação do modelo — formato breve

**Procedimento actualizado em:** 2026-10-12. Esta revisão altera o formato e o procedimento; não revalida os catálogos ou selectores documentados em 2026-10-05.

**Saída adequada:** `Validado o modelo`, sem configuração, fonte ou justificação visíveis.

**Saída com mudança:** `Alterar modelo para <destino em português>`; logo depois, a prompt de continuação pronta a colar. Exemplo: `Alterar modelo para ChatGPT 6.1 Sol Elevado`. Indicar a superfície quando necessária. Parar antes de executar.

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

**Modelo Sol de trabalho:** preferir GPT-6.1 Sol quando disponível na conta e na superfície; usar GPT-6 Sol enquanto a implantação não o disponibilizar, ou GPT-5.6 Sol durante a transição, se for a opção disponível. Confirmar internamente o nome efectivo [O1].

**Modelo Claude incluído:** usar Sonnet 5.5 em redacção corrente; Opus 5.5 para revisão exigente quando incluído e visível. Se não aparecerem, usar um modelo incluído na subscrição, com o nome efectivo confirmado internamente. Fable não é uma alternativa incluída no Pro [C5][C7][C8].

| Tipo de tarefa | Plataforma > superfície > modelo > esforço/modo |
|---|---|
| Pergunta curta ou edição breve de texto | manter a configuração actual; numa conversa nova: ChatGPT > Chat > modelo disponível > predefinido |
| Pesquisa actual com fontes | Gemini > Gemini web > Pro disponível > Deep Research para pesquisa extensa, ou pesquisa web disponível para consulta breve; usar ChatGPT Work/Codex quando forem necessárias acções, ficheiros finais ou validação cruzada [G3] |
| Análise densa, ou decisão entre três ou mais opções com riscos ou critérios | ChatGPT > Work/Codex > Sol de trabalho > High; Extra High apenas quando a dificuldade o justificar |
| Redacção longa, tradução ou revisão editorial | Claude > Claude Chat/Project > Claude incluído adequado à exigência > Medium; High quando a revisão o exigir, com Thinking conforme modelo. Usar ChatGPT Work/Codex quando for necessário produzir e validar o ficheiro final |
| Programação curta e bem delimitada | ChatGPT > Work/Codex > GPT-6 Luna, se disponível; caso contrário GPT-5.6 Terra disponível > Medium [O3] |
| Repositório ou pasta com várias etapas | manter a superfície onde o projecto já está; num projecto novo: ChatGPT > Work local/Codex > Sol de trabalho > High; usar Claude Cowork/Code quando o projecto já estiver nessa plataforma |
| Muitos documentos ou contexto longo | Gemini > Gem com fontes > Pro disponível > Extended quando disponível; usar Claude Project quando o trabalho for sobretudo leitura, síntese e redacção |
| Processamento repetitivo e de baixo custo | ChatGPT > Work local/Codex > GPT-6 Luna, se disponível; caso contrário GPT-5.6 Luna disponível > Light/Low; ajustar apenas se a validação exigir |
| Criar ou editar Word | Microsoft Copilot > Word > selector disponível ou modelo não exposto > Chat/Draft/Rewrite conforme interface; usar ChatGPT Work/Codex quando forem necessários vários ficheiros, validação ou acabamento fora do Word |
| Criar ou editar Excel | Microsoft Copilot > Excel > selector disponível ou modelo não exposto > análise disponível na aplicação; usar ChatGPT Work/Codex quando forem necessários scripts, tratamento em lote ou validação técnica |
| Criar ou editar PowerPoint | Microsoft Copilot > PowerPoint > selector disponível ou modelo não exposto > criação/edição na aplicação; usar ChatGPT Work/Codex para investigação, estrutura ou produção multificheiro |
| Criar ou editar PDF | ChatGPT > Work/Codex > Sol de trabalho > Medium; usar aplicação nativa apropriada para alterações que exijam edição visual ou formulários |
| Executar acções em sites, aplicações ou contas autenticadas | ChatGPT > Work local/Codex com navegador ou ferramenta autorizada > Sol de trabalho > Medium; manter aprovações activas para acções externas e irreversíveis |
| Imagem | Microsoft Copilot > Designer > modelo não exposto > criação/edição; usar Gemini ou ChatGPT quando forem necessárias instruções complexas, variantes ou integração num entregável |
| Áudio ou vídeo | Gemini > Gemini web > modelo/ferramenta multimodal efectivamente disponível no AI Pro > predefinido; usar ChatGPT Work/Codex quando o resultado tiver de ser integrado noutro entregável |
| Dados que não podem sair do computador | Indicar brevemente: sem uma instalação local expressamente validada nas instruções privadas, não existe rota operacional. Não enviar para qualquer serviço cloud, incluindo Gemini, ChatGPT, Claude e Microsoft Copilot |
| Qualquer outro caso | manter a configuração actual |

**Controles distintos:** esforço de raciocínio, velocidade e aprovação são campos diferentes. Standard de velocidade não significa Low de raciocínio; Manual/Auto no Cowork são modos de autorização. Confirmar em silêncio os campos relevantes para a rota, conforme expostos pelo cliente [O1][C3].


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


## Fontes verificadas

**Verificação documental:** páginas oficiais abertas em 2026-10-05. Os planos e selectores de uma sessão têm de ser confirmados separadamente. O limite de revisão é uma regra interna; mudanças anunciadas exigem confirmação na data indicada.

| ID | Plataforma e assunto | Fonte oficial | Verificada em |
|---|---|---|---|
| O1 | OpenAI — modelos, superfícies, esforço e retiradas | [OpenAI Docs — Models][O1] | 2026-10-05 |
| O2 | OpenAI — Plus, utilização partilhada e velocidade | [OpenAI Docs — Pricing][O2] | 2026-10-05 |
| O3 | OpenAI — adequação do modelo ao trabalho | [OpenAI Docs — Model selection][O3] | 2026-10-05 |
| O4 | OpenAI — Work e acesso local/cloud | [OpenAI Docs — Get started with Work][O4] | 2026-10-05 |
| G1 | Gemini — AI Pro, modelos, pensamento e limites | [Gemini Apps Help — Limits & upgrades][G1] | 2026-10-05 |
| G2 | Gemini — instruções e fontes de Gems | [Gemini Apps Help — Tips for custom Gems][G2] | 2026-10-05 |
| G3 | Gemini — Deep Research e modelos admitidos | [Gemini Apps Help — Use Deep Research][G3] | 2026-10-05 |
| G4 | Gemini — fontes do Drive em Gems | [Gemini Apps Help — Use Gems][G4] | 2026-10-05 |
| M1 | Microsoft — limites, créditos e benefício do titular | [Microsoft Support — AI credits and limits][M1] | 2026-10-05 |
| M2 | Microsoft — aplicações incluídas no Familiar | [Microsoft Support — Copilot in Microsoft 365][M2] | 2026-10-05 |
| M3 | Microsoft — modos de conversa | [Microsoft Support — Conversation modes][M3] | 2026-10-05 |
| M4 | Microsoft — referência de 60 créditos/mês | [Microsoft Support — AI in Notepad, AI Credits][M4] | 2026-10-05 |
| C1 | Claude — Pro, sessão e limite semanal | [Claude Help — What is the Pro plan?][C1] | 2026-10-05 |
| C2 | Claude — esforço e Thinking | [Claude Help — Model, effort and thinking][C2] | 2026-10-05 |
| C3 | Claude — Cowork, acesso e permissões | [Claude Help — Get started with Cowork][C3] | 2026-10-05 |
| C4 | Claude — mudança de 2026-10-06 | [Claude Help — Cowork on web, desktop and mobile][C4] | 2026-10-05 |
| C5 | Claude — Fable e facturação por plano | [Claude Help — Fable models on your plan][C5] | 2026-10-05 |
| C6 | Claude — Code incluído e autenticação API | [Claude Help — Code with Pro or Max][C6] | 2026-10-05 |
| C7 | Claude — Sonnet 5.5 | [Anthropic — Introducing Sonnet 5.5][C7] | 2026-10-05 |
| C8 | Claude — Opus 5.5 | [Anthropic — Introducing Opus 5.5][C8] | 2026-10-05 |

[O1]: https://learn.chatgpt.com/docs/models
[O2]: https://learn.chatgpt.com/docs/pricing
[O3]: https://learn.chatgpt.com/docs/model-selection
[O4]: https://learn.chatgpt.com/docs/get-started-with-work
[G1]: https://support.google.com/gemini/answer/16275805?hl=en
[G2]: https://support.google.com/gemini/answer/15235603?hl=en
[G3]: https://support.google.com/gemini/answer/15719111?hl=en
[G4]: https://support.google.com/gemini/answer/15146780?hl=en
[M1]: https://support.microsoft.com/en-us/microsoft-365-copilot/ai-credits-and-limits-for-microsoft-365-subscriptions
[M2]: https://support.microsoft.com/en-us/microsoft-365-copilot/copilot-in-microsoft-365-personal-family-and-premium
[M3]: https://support.microsoft.com/en-us/microsoft-copilot/conversation-modes-in-microsoft-copilot
[M4]: https://support.microsoft.com/en-us/windows/ai/ai-apps/enhance-your-writing-with-ai-in-notepad
[C1]: https://support.claude.com/en/articles/8325606-what-is-the-pro-plan
[C2]: https://support.claude.com/en/articles/8664678-change-the-model-effort-and-thinking-settings
[C3]: https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork
[C4]: https://support.claude.com/en/articles/15520349-use-claude-cowork-on-web-desktop-and-mobile
[C5]: https://support.claude.com/en/articles/15424964-claude-fable-models-on-your-plan
[C6]: https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-or-max-plan
[C7]: https://www.anthropic.com/claude-sonnet-5-5
[C8]: https://www.anthropic.com/claude-opus-5-5
