# KRON 1.0 — Candidato a lançamento (RC)

Estado em 2026-11-04: **CANDIDATO EM HOMOLOGAÇÃO**, não aprovado para produção.

## Referência de código
- Branch: `feat/tecnico-mobile-equipe`
- Commit-base original do candidato visual: `402277f11799d053431b08c69ada203d7a3c4c38`
- **Nova RC com correções da ponte legada:** `f5d685e3b1a383ccc8dc2e049af290c1bc072a73` (Preview verificado pela Vercel em 2026-11-04)
- Preview deve ser gerado somente após testes locais.
- Não promover a `main`/produção nem ativar Enforcement 6.3B sem autorização explícita.

## Gate A — Qualidade local [TESTES E BUILD APROVADOS; BENCHMARK PENDENTE]
- [x] `git pull --ff-only` (log local: atualização `402277f` → `f5d685e`, fast-forward)
- [x] `npm test` 100% aprovado (**165/165 testes, 34/34 arquivos**; log local de 2026-11-04)
- [x] `npx tsc --noEmit` sem erros (log local)
- [x] `npm run build` concluído (Vite, **3032 módulos; 32,42 s**; log local de 2026-11-04)
- [ ] Conferir warnings e bundles mais pesados; benchmark real de navegação.

## Gate B — Preview [NOVA RC READY; HOMOLOGAÇÃO DOS FLUXOS MIGRADOS PENDENTE]
- [x] **Nova RC:** `npx vercel` READY; URL `https://manutencao-industria-6ily0hmm5-vieiraeuller2-8287s-projects.vercel.app`; verificado por Vercel como `dpl_HGrKGRrLaBCcMBta7A78tQ6RtjUB`, Preview, SHA `f5d685e3b1a383ccc8dc2e049af290c1bc072a73`.
- [x] **Nova RC:** usuário confirmou em 2026-11-04 que as consultas de Histórico de OS, Obras, Lubrificação, Notas Fiscais e Serviços Externos funcionaram no Preview. **Escopo informado:** leitura/navegação em conta autorizada, sem comprovação de mutações ou testes de permissões negativas.
- [ ] **Nova RC:** testes reais de gravações somente em ambiente/conta de teste e contratos de permissões por perfil (inclusive negações e rollback).
- [ ] **Nova RC:** validar gravação de OS em ambiente de teste autorizado (não gravar OS de teste na base operacional), sessão, idempotência e confirmação de horímetro.
- [ ] **Nova RC:** garantir que QR público e fluxo QR de OS não sofreram regressão.
- [x] Homologação visual de Lançamento de OS declarada pelo usuário em 2026-11-04, sem gravação real (não equivale a teste negativo do backend).
- [x] Homologação visual de Equipe declarada pelo usuário em 2026-11-04 (busca, filtros, Exibir mais e estados).
- [ ] Conferir desktop/mobile e regressões de Histórico de OS
- [ ] Matriz de perfis ADM, PCM, GESTAO, TECNICO e teste de acesso negado
- [ ] Verificar recuperação após indisponibilidade do GAS e respostas inválidas

## Retomada de 2026-11-25 — inspeção de estado e hardening sem deploy

- [x] Memória Obsidian lida: `JARVIS/JARVIS_BRAIN/10_PROJECTS/CONTROLE_MANUTENCAO_INDUSTRIAL/SESSIONS/KRON_MEMORIA_CONTINUIDADE_2026-11-04.md`.
- [x] GitHub confirmado antes das novas alterações: branch `feat/tecnico-mobile-equipe` em `6cbc423`, `main` ainda em `8364fe5`; produção não foi alterada nesta retomada.
- [x] Vercel Preview existente continua `READY`, `dpl_HGrKGRrLaBCcMBta7A78tQ6RtjUB`, SHA `f5d685e`.
- [x] Vercel Production ainda não lista `GAS_WEBAPP_URL`, `SESSION_COOKIE_SECRET` ou `LEGACY_SHEETS_GAS_URL`; nenhum segredo foi lido, copiado ou configurado.
- [x] `api/proxy.ts`: erro bruto de fetch (potencialmente com URL de token) não é mais registrado. Novo teste de regressão em `src/test/auth62-revogacao-integracao.test.ts`; **alterações ainda aguardam execução de testes e novo Preview**.
- [ ] Executar `npm test`, `npx tsc --noEmit` e `npm run build` depois do pull, sem publicar Production.
- [x] Identificar projeto GAS candidato via link enviado: Google Drive confirmou o nome **INDUSTRIA**, MIME `application/vnd.google-apps.script`, Script ID `1KeJfc3EnVuUvS9kVZd5YZSh98akbr96INxWuEIBmk-0wYcF7VRbiaUT9`. Isso **não comprova** que é a implantação usada por Vercel/QR.
- [x] **Clone e auditoria do GAS realizados:** `clasp clone-script` baixou 103 arquivos de HEAD e v53; usuário conferiu hashes de cada arquivo sem diferenças e enviou os dois ZIPs. Auditoria estática consolidada em `AUDITORIA_KRON_AUTH62_GAS_V53_2026-11-26.md` (Obsidian/Drive restrito); **não copiar ZIPs, segredos ou relatório sensível ao GitHub**.
- [x] **Conferência de identificação:** implantação v53 `AKfycbzz1dTU7HVTScVtb37rxAqSR7X0OQmUiZcfvePwGkWM2LaKx1JRSwcEDKnRPMJBPxS7mw` coincide com a URL legada registrada no KRON. Não presumir que v53 seja o único deployment ativo ou que HEAD seja igual ao publicado.
- [x] **Receber e analisar HEAD/v53:** 103 arquivos comparados, análise estática concluída; sem invocar endpoints operacionais, e sem demonstrar revogação/bypass por testes reais.
- [x] Acesso read-only a código HEAD/v53 e lista de implantações; usuário confirmou via captura de tela em 26/11/2026 **dois estados das Script Properties**. Outros vínculos de implantação e cenários de segurança reais permanecem pendentes.
- [ ] Validar a revogação imediata de sessões e divergência `ATIVO` vs `STATUS` em conta de teste; confirmar permissão no GAS legado público.
- [ ] Configurar variáveis de Production **apenas** depois de confirmar endpoints e política de segredos; stage Production com rollback sob autorização explícita.

## Gate C — AUTH62 e Enforcement 6.3B [AUDITORIA ESTÁTICA REALIZADA; BLOQUEIOS P0, NÃO ATIVAR]
- [x] **Estado da configuração visto na tela de Script Properties em 26/11/2026:** `AUTH63B_ENFORCEMENT_ENABLED_V1 = NAO`; `AUTH63B_UNMAPPED_FAIL_CLOSED_V1 = SIM`. Informação confirmada por captura de tela enviada pelo usuário; nenhuma propriedade foi alterada. **O segundo valor não ativa o Enforcement enquanto o primeiro estiver em NAO.**
- [ ] **Manter Enforcement OFF.** Antes de propor ativação, corrigir rotas não autorizadas e segredos, conferir exceções QR/Telegram e executar testes isolados de autorização/revogação com rollback. **Decisão atual: NO-GO.**
- [x] Revisão do código no GitHub e das configurações/metadata da Vercel; ver `docs/AUDITORIA_FINAL_AUTH62_KRON_RC1.md`.
- [ ] **P0** Vercel Production não lista `GAS_WEBAPP_URL` nem `SESSION_COOKIE_SECRET` (aparecem em Preview/Development); configurar/revalidar somente no ambiente correto.
- [ ] **P0 (corrigido no código, testes simulados aprovados, backend real pendente)**: gravação OS, Obras, consultas/cadastros por `sheets-external` e Lubrificação usam API intermediária. 12 testes novos passaram, mas falta homologação dos contratos reais e bloqueio de bypass direto ao GAS; consultar `docs/RC1_CORRECOES_SEGURANCA_PENDENTES.md`.
- [ ] **P0** Corrigir riscos apontados na auditoria estática do GAS v53 e validar a revogação de sessões; usuário confirmou duas propriedades, mas faltam testes reais e autorizações das rotas protegidas.
- [x] Projeto Apps Script INDUSTRIA identificado; 103 arquivos de HEAD/v53 exportados e analisados. Drive direto retornava 403; obtenção ocorreu via `clasp`. Isso não comprova a cobertura de outros deployments ou backends legados.
- [ ] Auditar o GAS efetivamente publicado: `doGet`/`doPost`, Shadow 6.3A, enforcement 6.3B e versão das rotas
- [ ] Confirmar por telemetria real que todas as actions protegidas são mapeadas e recebem `session_token`
- [ ] Confirmar exceções intencionais de rotas públicas, QR, relatórios públicos e integrações servidor-servidor
- [ ] Executar casos negativos: sem token, token expirado/revogado, permissão insuficiente, actions desconhecidas e bypass direto do GAS
- [ ] Inspecionar diferença `ATIVO`/`STATUS` do AUTH62 e revogação de sessões/caches com conta de teste autorizada
- [x] Conferir o valor atual de `AUTH63B_UNMAPPED_FAIL_CLOSED_V1` por captura (`SIM`); política de logs, cobertura do mapeamento e exceções ainda exigem auditoria/testes antes de tratar 6.3B como proteção abrangente.
- [ ] Definir janela controlada, monitoramento de ACCESS_DENIED e rollback das Script Properties

### Stage de hardening offline preparado — 27/11/2026 (NÃO PUBLICADO)

- [x] Pacote privado `KRON_HARDENING_STAGE_V1.zip` gerado localmente a partir dos ZIPs fornecidos pelo usuário; contém **apenas patcher/helper/testes/instruções** (não contém as fontes completas ou credenciais do GAS).
- [x] Stage inclui proposta de guarda AUTH62 para `registrar_os`, leitura por POST privado `kron_sheet_read`, sanitização `LOGS_API`, neutralização dos literais de credenciais e desativação temporária do webhook HTTP Telegram em ambiente de teste.
- [x] Preparado patch correspondente de `api/legacy-sheets.ts` em **cópia local isolada** para o contrato POST. Nenhum arquivo desse stage foi enviado ao GitHub, nenhum deployment/GAS/Script Property/conta operacional foi alterado.
- [x] Verificação: **103 arquivos JS sem erro de sintaxe; 16 testes offline com mocks passaram**. **Não representam homologação real**.
- [ ] Identificar se Telegram usa webhook/polling e quais integrações consomem `?sheet` antes de aplicar; um deploy unilateral quebraria consultas/webhook.
- [ ] Revisar autenticação das outras actions, revogação de sessão, rotação de segredos, compatibilidade do 6.3B com `kron_sheet_read`, contratos de gravação legada e testes em backend separado com dados fictícios.
- [ ] **NO-GO:** continuar com Enforcement OFF e sem qualquer deploy produtivo; aguardar testes reais e aprovação.

### Telegram / lubrificação — 27/11/2026 (STAGE V2 SOMENTE LOCAL)

- [x] Usuário confirmou que **cadastra** informações pelo bot, sobretudo **lubrificação**, além de NF, serviços e obras. Portanto, **não desabilitar o Telegram produtivo**; stage V1 bloqueou somente a entrada HTTP da cópia offline, não o polling real.
- [x] Usuário executou `apply_stage.mjs`, `patch_vercel_preview.mjs` e `test_stage.mjs` no PC: **16/16 testes offline aprovados**, Stage GAS gerado (104 arquivos) e Stage Vercel criado; nenhuma publicação.
- [x] Revisão do V53: `processarTelegramPolling` via `getUpdates` trata lubrificação/horímetros/obras/NF/serviços; a rota HTTP `handleTelegramMessageSafe` cobre menos comandos. **Não inferir qual mecanismo está ativo só por ver código.**
- [x] Preparado **Stage V2 offline, não implantado**, com guard duplo de usuário e chat para polling, logs Telegram minimizados e prevenção de webhook HTTP direto; **18/18 testes offline** e **104 JS com sintaxe válida**. Pacote privado `KRON_TELEGRAM_STAGE_V2.zip` não foi adicionado ao repositório.
- [x] **Acionador Telegram confirmado por captura em 27/11/2026:** `processarTelegramPolling` com origem baseada no tempo, contador a cada 1 minuto, implantação selecionada `Teste`, taxa de erros exibida 0,45%. Tela mostra 5 acionadores e outra linha com 38,1% de erros — **não atribuir à função sem identificar a linha**. Nenhuma configuração foi alterada.
- [x] **Stage V2 executado pelo usuário em 27/11/2026:** cópia `KRON-GAS-STAGE-V2` criada localmente (105 arquivos) e **18/18 testes offline passaram**; nenhuma implantação ou propriedade alterada. Não confundir com validação operacional do bot.
- [x] **Execuções Apps Script enviadas em 27/11/2026:** tela com **200 execuções** exibidas (filtro últimas 24h); **199 Concluído, 1 Falha**. Foram **185 execuções de `processarTelegramPolling`** (184 Concluído; 1 Falha em **27/11 10:43:41**, 0 s), **12** de `kpi53AutoExecutarCiclo20260919` e **3** de `kpiFase49AExecutarCicloAutomatico20260915` (todas concluídas na amostra). Última execução do polling mostrada: **12:11:41**, concluída em **10,817 s**. Isto comprova execução, **não entrega/processamento correto das mensagens nem gravação da lubrificação**.
- [ ] **Investigar detalhes da Falha às 10:43:41** pela tela Execuções (mensagem de erro sanitizada, sem token/chat ID/dados pessoais); confirmar se foi erro de plataforma/tempo, concorrência, offset ou lógica. A taxa de erros 38,1% de outro acionador ainda precisa ter função identificada e não se explica por essa amostra de 200 linhas.
- [ ] Identificar as funções e os eventos das outras linhas com falha; auditar execução/erros do acionador sem disparar funções; verificar estado do webhook e preparar allowlists apenas no projeto GAS de homologação, sem IDs e tokens no GitHub.
- [ ] **Não publicar V2 sem preparar allowlists** `TELEGRAM_ALLOWED_CHAT_IDS` e `TELEGRAM_ALLOWED_USER_IDS`: por desenho, a ausência delas rejeita TODOS os cadastros. Revalidar bot, cadastros, alertas e rotação de token em ambiente sintético.
- [ ] Resolver riscos de idempotência/offset em falhas do polling e autorização por perfil antes de alterar produção. Sem mudança no Web App, Production, propriedades ou gatilhos.

### Incidente Telegram — 27/11/2026 (credencial exposta em mensagem de erro; ação urgente)

- [x] Usuário compartilhou 3 falhas reais do `processarTelegramPolling`: 27/11 às 10:43:41 (0 s, sem log); 27/11 às 08:11:41 (480,18 s, erro interno Google); 26/11 às 12:22:41 (5,302 s, `Address unavailable` em `getUpdates`). **O log expôs o token integral do bot embutido na URL. NÃO registrar nem copiar o token, URL completa ou qualquer credencial para este repositório.**
- [x] Causa técnica do vazamento confirmada na cópia V53: `Código.js`, `processarTelegramPolling`, chamada `UrlFetchApp.fetch(url)` sem `try/catch` ao redor da requisição, linha ~2401; exceção de rede pode registrar URL contendo token. V53 também registra o último `update_id` como processado mesmo após erro de negócio: risco de perda não confirmada de lançamento. São achados estáticos; execução real não foi adulterada.
- [ ] **URGENTE** revogar/rotacionar token no BotFather em janela coordenada: preparar leitura do token por Script Properties, garantir atualizações em TODOS os consumidores do bot, atualizar propriedade de forma privada, validar polling e registros com dados autorizados e revogar token antigo. Nunca enviar token ao chat/Drive/GitHub. Até a rotação, tratar token antigo como comprometido.
- [ ] Implementar tratamento seguro de erro de `getUpdates` sem ecoar URL e logs sanitizados; corrigir consistência de `LAST_TELEGRAM_UPDATE_ID` e idempotência dos lançamentos (principalmente lubrificação), evitando reprocessar ou descartar updates indevidamente; validar em projeto e bot isolados.
- [ ] Verificar integridade das lubrificações ao redor das falhas e confirmar qual acionador teve 38,1% de erro; `Concluído` não comprova gravação em planilha. **Não publicar stage V1/V2 nem alterar acionadores automaticamente.**

### Hotfix mínimo Telegram V3 — preparado em 28/11/2026 (NÃO PUBLICADO)

- [x] Criado pacote privado `KRON_TELEGRAM_HOTFIX_V3.zip` de **scripts de transformação, testes e roteiro**, sem código-fonte completo e sem segredos. Aplica-se sobre cópia local atualizada do GAS, fora do repositório.
- [x] Escopo proposto: **apenas `Código.js`**, lendo token em `TELEGRAM_BOT_TOKEN` (Script Properties), tratando exceções de rede e respostas da API sem ecoar URL/token, reduzindo logs de mensagens. Preserva o polling, os comandos, acionadores e as demais funções. **Não usar Stage V1/V2 para este corte emergencial.**
- [x] Testado offline: **14/14** testes sobre cópia da V53; inclui erro de rede com URL contendo token sintético, resposta inválida, erro de API, consulta sem updates e processamento válido. Os demais 102 arquivos e manifesto permanecem idênticos.
- [ ] **NÃO PUBLICAR sem preparação:** `TELEGRAM_BOT_TOKEN` precisa estar configurada no projeto autorizado ANTES de ativar o código que a lê; caso contrário o bot para. Fazer backup HEAD novo, comparar diferenças, preparar janela e validar todos os consumidores (polling, alertas, Web Apps versionados).
- [ ] Revogar token exposto via BotFather **em troca coordenada**, colocar token novo na propriedade sem expor a credencial e validar um lançamento de lubrificação autorizado. Depois revisar proteção por usuário/chat (Stage V2), idempotência/offset, rotas públicas e outros P0.
- [ ] **Risco remanescente explícito:** o hotfix não resolve avanço de `LAST_TELEGRAM_UPDATE_ID` após falha de processamento. Corrigir depois com idempotência e reconciliação. Nenhum deploy, push, acionador ou propriedade foi alterado neste passo.

### Validação local e preparação do corte Telegram — 01/12/2026 (SEM PUBLICAÇÃO)

- [x] Usuário executou `preparar_hotfix.mjs` e `testar_hotfix.mjs` no computador: **14/14 testes offline aprovados**; stage privado `KRON-GAS-TELEGRAM-HOTFIX-V3` com 103 arquivos; somente `Código.js` alterado, outros scripts e manifesto idênticos; nenhuma autenticação clasp copiada.
- [x] Confirmada limitação do V3: teste de falha de processamento documenta que o risco de avanço do offset permanece; aprovação offline não equivale a homologação real.
- [ ] Próximo gate: exportar HEAD atualizado em pasta privada nova, comparar hashes individuais com V53, verificar implantações e inventariar todos os consumidores do token (incluindo alertas e Web Apps versionados) sem imprimir segredos. Se houver drift, interromper e reavaliar patch. Preservar backup e preparar rollback que use a credencial nova, nunca a revogada.
- [ ] Após preflight e autorização explícita de janela: coordenar troca do token via BotFather, configurar `TELEGRAM_BOT_TOKEN` de modo privado, aplicar hotfix mínimo compatível e validar polling e alertas, sem gravações de teste na base operacional. Não confundir alteração de HEAD com atualização de deployments versionados.
- [ ] Somente após contenção da credencial exposta, avançar para correção de offset/idempotência e demais gates de segurança. Manter Enforcement OFF; sem publicar Stage V1/V2.

### Backup pré-corte Telegram — 01/12/2026 (SEM PUBLICAÇÃO)

- [x] Usuário exportou HEAD atualizado para pasta privada `KRON-GAS-PRE-CUTOVER-20261201-125318`; 103 arquivos clonados. Comparação SHA-256 por caminho com V53: 103/103, nenhuma diferença. Implantacoes listadas: HEAD, v11, v9 e v53, mesmos IDs registrados anteriormente.
- [ ] Inventariar referências ao token e chamadas Telegram em todos os scripts HEAD e V3, além de consumidores externos e deployments versionados. Não imprimir valores de credenciais nem enviar fontes privadas ao GitHub. Confirmar impacto antes da revogação.
- [ ] Preparar rollback funcional com token novo, preservar offset e definir janela autorizada; backup do código não equivale a backup de propriedades/planilhas nem comprova rollback operacional. Nenhuma mudança produtiva feita nesta etapa.

### Inventário inicial de consumidores Telegram — 01/12/2026 (SOMENTE LEITURA)

- [x] Varredura local de HEAD e Hotfix V3 por nomes/linhas, sem imprimir segredos: `Código.js` tem literal de token no HEAD (linha 7), ausente no V3; V3 referencia `TELEGRAM_BOT_TOKEN`. Polling, envio, webhook e offset continuam referenciados.
- [x] Identificado segundo consumidor `TelegramProximasPreventivas.js` (referências TOKEN nas linhas 8, 757, 764, 765, 767; API/envio nas linhas 472/474), idêntico no HEAD e no V3. Nenhum literal foi detectado nesse arquivo pela expressão utilizada; isso não prova que use a mesma propriedade ou o mesmo bot.
- [ ] Conferir resolução da credencial dos avisos de preventivas, inclusive propriedades alternativas e fallback; identificar consumidores de v9/v11/v53 e externos antes do corte. Não revogar sem plano funcional com novo token e não reativar credencial comprometida. Nenhuma mudança em GAS, propriedades, acionadores ou produção.

### Propriedades dos alertas de preventivas — 01/12/2026 (SOMENTE LEITURA)

- [x] Inspeção local identificou consulta literal a `TELEGRAM_TOKEN` em `TelegramProximasPreventivas.js`, função `pmTgPrev_obterToken_`, e propriedade `TELEGRAM_ALERT_CHAT_IDS`. Hotfix V3 usa `TELEGRAM_BOT_TOKEN` em `Código.js`; nomes distintos não demonstram bots distintos nem igualdade dos valores.
- [ ] Conferir implementação do resolvedor `pmTgPrev_obterToken_` e inicialização/fallback de token, sem expor valores. Verificar presença das duas propriedades no projeto, identificar se alertas e polling utilizam o mesmo bot e preparar configuração compatível. Se houver fallback para global ou dependência em deployments versionados, revisar antes do corte. Não executar funções de configurar, testar envio, instalar trigger ou limpar controle.
- [ ] Credencial exposta continua exigindo contenção urgente; não restaurar token revogado no rollback. Nenhuma alteração produtiva ou envio real realizado nesta etapa.

### Fallback de credencial Telegram — 01/12/2026 (SEM PUBLICAÇÃO)

- [x] Usuário forneceu função `pmTgPrev_obterToken_`: consulta Script Properties `TELEGRAM_TOKEN`, retorna se não vazia, senão tenta variável global `TELEGRAM_TOKEN`, e retorna vazio se indisponível. Usuário informa ausência de `TELEGRAM_TOKEN`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_ALERT_CHAT_IDS` e `LAST_TELEGRAM_UPDATE_ID` nas Script Properties do projeto INDUSTRIA. Não foram lidos valores.
- [ ] Confirmar definição da variável global no HEAD e no V3, serviço/escopo de persistência do offset e consumidores versionados. Ausência da chave no painel não demonstra inexistência de offset em outro escopo; não inicializar, limpar ou sobrescrever offset. Se global for preservada e passar a ler `TELEGRAM_BOT_TOKEN`, fallback de alertas pode continuar compatível no HEAD; verificar antes do corte. Conferir configuração real de destinatários sem expor IDs.
- [ ] Priorizar contenção da credencial comprometida: janela curta autorizada, revogação BotFather e configuração privada, plano de recuperação com credencial nova; não reusar token antigo nem publicar stages V1/V2. Nenhuma propriedade, acionador ou deployment alterado nesta etapa.

### Compatibilidade da variável global e offset — 01/12/2026 (SEM PUBLICAÇÃO)

- [x] Usuário confirmou por inspeção local: HEAD declara `TELEGRAM_TOKEN` como literal; V3 mantém o mesmo identificador global, inicializado a partir de Script Properties `TELEGRAM_BOT_TOKEN` (ou vazio). O fallback de `pmTgPrev_obterToken_` é, portanto, estruturalmente compatível no mesmo código HEAD após configurar a propriedade; ainda não testado em execução real dos alertas.
- [x] `processarTelegramPolling` lê e grava `LAST_TELEGRAM_UPDATE_ID` em Script Properties no HEAD e na V3; ausência informada no painel merece reconferência no projeto/conta corretos. Não criar, redefinir ou limpar a chave nem executar rotinas de reset. V3 mantém avanço em catch, risco pendente de perda de lançamento.
- [ ] Último preflight: confirmar estado da chave sem divulgar valor, auditar referências do token comprometido nas versões 9/11 e dependências externas, confirmar gatilhos e consumidores ativos e janela de corte; rollback deve preservar leitura de propriedade e credencial nova. Não reproduzir IDs operacionais, tokens ou fontes privadas no GitHub. Nenhuma alteração em GAS ou deploy realizada.

### Auditoria de versões antigas Telegram — 01/12/2026 (SEM PUBLICAÇÃO)

- [x] Usuário clonou versões 9 e 11 em pastas privadas: 2 arquivos cada (`Código.js`, `appsscript.json`); varredura local apresentada sem ocorrências de literal no formato pesquisado, API Telegram, getUpdates ou setWebhook. Não comprova inexistência de consumidores externos; nenhuma alteração proposta nessas duas versões para o hotfix.
- [ ] Preparar corte autorizado: reconferir projeto e estado do offset sem divulgar valor, confirmar uso de alertas/consumidores externos e Web App v53, preservar lançamentos pendentes, validar V3 sobre backup local, definir janela curta. HEAD e v53 são independentes quanto à versão do código; revogação do token afeta também consumidores antigos que ainda usem o literal.
- [ ] Rollback não pode restaurar token comprometido; caso V3 falhe, conter bot e corrigir com credencial nova em propriedade, preservando offset e deduplicação. Não declarar rollback operacional comprovado. Não alterar deploy versionado v53, acionadores ou Script Properties sem autorização específica; não ativar Enforcement.

### Revalidação final V3 contra backup pré-corte — 01/12/2026

- [x] Usuário executou novamente `testar_hotfix.mjs` comparando stage V3 com `KRON-GAS-PRE-CUTOVER-20261201-125318`: **14/14 testes offline aprovados**, apenas `Código.js` modificado, demais scripts e manifesto idênticos. Teste de falha de processamento documenta risco remanescente de avanço do offset. Não houve teste real de API.
- [ ] Próximo passo: corte controlado do token comprometido no BotFather, com configuração privada de `TELEGRAM_BOT_TOKEN`, aplicação mínima no HEAD e conferência de execuções/polling/alertas. Não alterar ou limpar offset/deduplicação, não restaurar token comprometido. Se execução falhar, conter o fluxo e corrigir mantendo nova credencial. V53 versionada não é atualizada automaticamente ao salvar HEAD; revisar consumidores e promover somente mediante autorização específica. Nenhuma publicação ou alteração de propriedades efetuada pelo assistente.

### Bloqueio na interface de Script Properties — 01/12/2026

- [ ] Usuário relata que as opções de editar/adicionar propriedades não aparecem na interface. Google documenta limite de 50 propriedades para inclusão manual; causa ainda não confirmada neste projeto. Diagnosticar quantidade e presença das chaves sem registrar valores; não excluir propriedades para liberar espaço. Confirmar se revogação já ocorreu e preparar entrada privada da nova credencial sem inserir segredo no código ou logs. Nenhuma alteração de GAS efetuada pelo assistente nesta etapa.

### Diagnóstico real de Script Properties — 01/12/2026

- [x] Execução manual de `KRON_diagnosticarPropriedadesTelegram` concluída às 15:16:50: 105 chaves; `TELEGRAM_TOKEN` e `TELEGRAM_BOT_TOKEN` ausentes; `TELEGRAM_ALERT_CHAT_IDS` e `LAST_TELEGRAM_UPDATE_ID` presentes. Corrige a observação anterior baseada no painel limitado. Nenhum valor lido no relatório ou compartilhado. Google documenta limite de 50 propriedades para inclusão manual; usar PropertiesService sem remover chaves.
- [ ] Diagnosticar se projeto é vinculado a planilha e se interface privada está disponível antes de inserir nova credencial; caso contrário preparar método privado apropriado. Não colocar token no fonte, logs, Drive ou GitHub; não criar endpoint público. Estado da revogação ainda não informado. Preservar offset e destinatários. Arquivo temporário de diagnóstico foi adicionado ao HEAD pelo usuário, sem publicação versionada.

### Interface privada para configuração Telegram — 02/12/2026

- [x] Usuário executou `KRON_verificarInterfaceSegura`: resultado `INTERFACE VINCULADA INDISPONIVEL`. Não prova que projeto seja independente, apenas indisponibilidade de UI nesse contexto.
- [ ] Alternativa proposta: configurador temporário no HEAD, exclusivamente no teste `/dev` restrito a editores, com desafio de uso único em cache, validação e gravação apenas de `TELEGRAM_BOT_TOKEN`, sem token no código, URL ou logs; não criar deployment público nem alterar versões existentes. Remover helper e rota temporária após configuração. Verificar antes da revogação. Nenhum configurador publicado ou testado nesta etapa; estado da revogação ainda desconhecido.

### Configurador temporário Telegram preparado — 02/12/2026

- [x] Captura do usuário confirma implantação de teste HEAD existente. Não criar nova implantação pública. Configurador privado `KRONConfiguradorTelegram.gs` preparado fora do repo: desafio temporário de 10 min em cache, lock, preflight sem gravação, gravação apenas de `TELEGRAM_BOT_TOKEN` se ausente, verificação de leitura, respostas genéricas e remoção do desafio após uso. Sem credencial no fonte ou URL.
- [x] Sintaxe e cenários offline com mocks verificados (acesso inválido, dry-run, formato inválido, lock, gravação, preservação de offset/destinatários, replay e logs). Não equivale a teste no GAS real. Integrar apenas uma rota exata temporária no doGet HEAD, usar exclusivamente /dev restrito a editores; remover rota/helper antes de qualquer publicação. Não executar funções operacionais para teste.
- [ ] Usuário deve conferir acesso privado e preflight antes de revogar; estado da revogação ainda não confirmado. Se token já revogado, priorizar recuperação; não restaurar credencial comprometida. Após salvar a propriedade, aplicar V3 com verificação de drift, retirar configurador e conferir execução real; não modificar deployment V53 sem autorização específica. Nenhuma alteração no GAS feita pelo assistente.

### Integração proposta do configurador privado — 02/12/2026

- [x] Revisado `doGet` fornecido pelo usuário e helper temporário. Instruída rota exclusiva `kron-config-telegram` por `e.pathInfo`, antes das rotas públicas, com verificação fail-closed da URL de desenvolvimento via `ScriptApp.getService().getUrl()`; mesma verificação proposta para a função RPC de gravação. Documentação Google confirma URL de desenvolvimento para execução web em modo dev; comportamento da RPC ainda precisa de preflight real. Não publicar helper em qualquer deployment versionado.
- [ ] Usuário deve inserir rota e guarda, abrir exclusivamente `/dev/kron-config-telegram`, executar gerador de desafio no editor e verificar acesso sem gravar. Não enviar desafio ou token ao chat. Após preflight, coordenar revogação (estado ainda não informado), configuração e V3; retirar rota/helper antes de publicação. Nenhuma alteração no GAS realizada pelo assistente nesta etapa.

### Credencial Telegram cadastrada — 02/12/2026

- [x] Captura enviada pelo usuário mostra `TOKEN SALVO E LEITURA CONFIRMADA.` no configurador temporário. Evidência de gravação/leitura reportada pelo configurador; não comprova validade do token na API ou revogação da credencial antiga. Nenhuma credencial foi compartilhada nesta captura.
- [ ] Aplicar `Código.js` do hotfix V3 no HEAD, após conferir ausência de alterações concorrentes além da rota temporária; remover rota e helper de configuração, preservar demais scripts/propriedades/offset. Executar diagnóstico read-only de `getMe` e `getWebhookInfo` com logs sanitizados (sem URL, token, IDs ou mensagens), conferir polling e validar lançamentos reais autorizados sem criar registros fictícios na base operacional. Confirmar revogação antiga pelo usuário.
- [ ] V53 permanece versionada separadamente; não atualizar deployments sem autorização específica. Corrigir offset/idempotência depois e avaliar outros caminhos de envio/logs. Rollback funcional não comprovado; nunca restaurar token revogado. Sem alteração de GAS pelo assistente.

### Validação real da credencial Telegram — 02/12/2026, 14h

- [x] Captura do usuário confirma execução de diagnóstico concluída entre 14:00:00 e 14:00:02: `getMe` autorizado, webhook inativo, propriedades de offset e destinatários presentes. Nenhum valor secreto registrado na evidência. Diagnóstico somente de leitura; presença das propriedades não comprova igualdade dos valores anteriores.
- [ ] Confirmar explicitamente que o token antigo foi revogado, que `Código.gs` V3 foi salvo no HEAD e que configurador e rota temporários foram removidos. Verificar execuções automáticas de `processarTelegramPolling` posteriores ao corte, confirmar identidade do bot esperado e reconciliar próximo lançamento legítimo de lubrificação com a planilha, sem lançar dados fictícios nem repetir mensagens sem verificar gravação.
- [ ] Validar alertas preventivos em contexto autorizado, revisar V53 versionada e consumidores legados. Risco de avanço do offset após falha permanece; corrigir em etapa isolada posterior. Não ativar Enforcement, não publicar Vercel nem modificar deployments sem autorização. Rollback funcional ainda não comprovado.

### Checkpoint Jarvis Brain e retomada acelerada — 02/12/2026

- [x] Memória Markdown `KRON_MEMORIA_CONTINUIDADE_2026-12-02.md` salva e verificada no Drive, pasta privada `JARVIS/JARVIS_BRAIN/10_PROJECTS/CONTROLE_MANUTENCAO_INDUSTRIAL/SESSIONS`, preservando histórico. Inclui estado, evidências, comandos e pendências, sem credenciais.
- [ ] Usuário marcou as três confirmações operacionais no checklist da conversa (revogação, V3 e remoção do configurador); tratar como declaração, não verificação independente. Conferir HEAD exportado contra V3, ausência da rota/helper, execuções automáticas e próximo lançamento legítimo. Em paralelo, atualizar/testar branch local após checar árvore limpa; não publicar sem gates P0 e rollback. Nova missão de integração ainda sem escopo, manter separada da RC.

### Revalidação local da RC — 02/12/2026

- [x] Log local: 166/166 testes em 34/34 arquivos (46,82 s), suite auth62-revogacao-integracao com 7 testes; TypeScript sem erros; Vite 5.4.19 build concluído, 3032 módulos, 29,52 s. Avisos Browserslist, React Router e dimensões de gráficos nos testes não bloquearam a compilação. Não confundir tempo de build com benchmark de navegação.
- [x] Comparação remota anterior mostrou 30 commits de avanço sobre f5d685e, sem divergência, apenas proxy, teste e checklist modificados. Log de testes não inclui SHA final, pull ou confirmação de backup dos assets locais; confirmar antes do Preview. Preservar public/kron-logo.png e public/kron-maintenance.mp4 não rastreados.
- [ ] Gerar Preview exclusivamente (projeto Vercel manutencao-industria), confirmar SHA, assets, proteção e READY; smoke tests autorizados sem mutações fictícias. Gates P0 GAS/AUTH62, offset, rollback e configuração Production permanecem pendentes. Não promover para produção.

### Novo Preview RC — 02/12/2026

- [x] Usuário executou `npx vercel deploy` (CLI 68.2.0); Ready em 35 s. Conector Vercel confirmou `dpl_ARNgiXbZsB3tVaGsMNptPsd52x3y`, Preview (target null), READY, SHA de metadados `71e00fc1ff1524264c8e5aada93b9376cdec6819`, branch `feat/tecnico-mobile-equipe`. URL: https://manutencao-industria-dv5gn25mz-vieiraeuller2-8287s-projects.vercel.app . Proteção Vercel Authentication reportada pelo CLI.
- [x] Árvore completa do deployment (335 arquivos) inclui logo e vídeo em public e dist. Assets locais ainda não rastreados no Git; metadado SHA não identifica sozinho o conteúdo integral de um deploy CLI com arquivos locais. Não confundir presença dos arquivos com teste de renderização.
- [ ] Homologação do novo Preview com usuário autorizado (login, consultas, QR, logout, negações); testes de gravação apenas em ambiente de teste autorizado. Verificar GAS HEAD, V53, AUTH62, polling/alertas, offset/idempotência e rollback antes de produção. Não ativar Enforcement 6.3B nem promover sem gates. Produção não foi alterada pelo comando de Preview.

### Homologação do Preview — suspeita de KPI operacional desatualizado (02/12/2026)

- [x] Usuário informou que interface está OK, mas apontou MTBF e intervalos invariáveis. Captura atual: 11778 OS, 2586 falhas confirmadas, 3971,3 h parada, 1,5 h MTTR, 499,7 h MTBF, 2464 intervalos. Memória privada `KPI_HISTORY.md` (24/09) registra snapshot 23/09: 10589 OS, 2586 falhas, 3971,2509 h parada, 1,5406 h MTTR, 499,7499 h MTBF, 2464 intervalos. Coincidência de KPIs de falha apesar de +1189 OS, condicionada a filtros equivalentes. Forte suspeita de camada de eventos desatualizada; não comprova fórmula errada nem que novas OS sejam elegíveis.
- [x] Revisão de DashboardExecutivo.tsx, use-kpi.ts e kpi-api.ts: cartão consome `kpi_operacional_resumo`, sem recálculo React; staleTime 60 s, refresh manual. Contrato prevê MTBF calendário entre fim de falha confirmada e início da próxima no mesmo ativo. Automação histórica: BD → detecção/fila → KPI_EVENTOS_OS → KPI_EVENTOS → KPI_PARADAS → API.
- [ ] Bloqueio de homologação do KPI: comparar filtros recentes, datas e contagens das fontes, execução e logs do ciclo Fase 4.9A; conferir ingestão de corretivas confirmadas, fila, deduplicação e versão API; não reconstruir/reprocessar em produção sem backup e autorização. Nenhuma alteração funcional realizada. Não promover para produção nem mudar fórmula no React.

### Investigação do consumidor automático KPI 4.9A — 03/12/2026

- [x] Usuário forneceu o orquestrador `kpi49AExecutarCiclo_` e entrada do trigger. Análise estática: verifica versões APPEND_ONLY_V1_1 e REPLACE_MERGE_V1, bloqueia transação aberta antes de recuperar ingestão, chama 4.7.1, valida/cria lote, roteia append ou replace/merge, valida commit. Retorna estados internos via `kpi49AFinalizar_`; conclusão do trigger não comprova atualização. `SEM_TRABALHO` pode significar ausência de pendências detectadas, não necessariamente ausência de OS novas.
- [ ] Identificar últimos estados internos e contagens nas camadas KPI mediante leitura somente; depois revisar `kpi49AFinalizar_` / `kpi49ALog_` se necessário, e rotina de ingestão conforme evidência. Não executar ciclo manual, reset, reconstrução, remoção de transação ou alteração de fórmula. Causa ainda não confirmada. Nenhum código GAS ou dado operacional modificado nesta etapa.

### Diagnóstico do log KPI 4.9A — 03/12/2026

- [x] Usuário forneceu `kpi49ALog_` e `kpi49AFinalizar_`. Log interno usa `KPI49A_CONFIG.ABA_LOG`, nove colunas (data, ciclo, etapa, sucesso, status, lote, transação, detalhe JSON e versão); etapa FIM e retorno normal inclusive com success=false. Logo status Concluído da plataforma não comprova sucesso de negócio.
- [ ] Diagnóstico read-only `KRON_diagnosticarAtualizacaoKPI` proposto: contagens aproximadas por última linha menos cabeçalho de BD e camadas derivadas, últimos 300 registros de log, distribuição dos estados FIM e últimos 15 ciclos sem expor identificadores nem JSON de detalhes. Aguardar evidência de execução para decidir investigação de fila/transação/versões/validação. Não executar consumidor manual, alterar gates, resetar fila ou reconstruir KPIs. Nenhuma alteração funcional realizada pelo assistente. Checkpoint Drive posterior à identificação da causa ainda pendente.

### Bloqueio operacional KPI 4.9A comprovado — 03/12/2026 07h52

- [x] Diagnóstico read-only do usuário: BD 11778, KPI_EVENTOS_OS 3226, KPI_EVENTOS 2851, KPI_PARADAS 2788, KPI_MAO_OBRA_OS 11778, KPI_MAO_OBRA_DIA 11938, KPI_CUSTO_EVENTOS 449. As três bases de eventos/paradas coincidem com snapshot de 23/09; HH/custo apresentam evolução. Contagens por última linha menos cabeçalho, não auditoria de conteúdo.
- [x] Aba KPI_LOG_AUTOMACAO_INCREMENTAL: 75/75 registros FIM na amostra de 300 registros retornam BLOQUEADO_VALIDACAO_LOTE. Últimos 15 ciclos aproximadamente horários, 02/12 17:02:46 a 03/12 07:02:43, success FALSE, lote presente, transação ausente no log. Bloqueio ocorre após recuperação de ingestão e antes de roteamento/commit, na condição validacao.lote_apto_48b !== true ou retorno ausente de kpiFase48A4ValidarUltimoLote20260914. Ainda não sabemos qual regra específica falha ou se o lote é o mesmo.
- [ ] Próximo passo: ler JSON detalhe.validacao do último FIM bloqueado (somente leitura, ocultar dados operacionais/IDs/credenciais), comparar lote com ciclos anteriores, revisar função de validação e regras específicas. Não desabilitar gate, limpar fila, fechar lote/tx manualmente, reconstruir KPI ou executar consumidor antes de diagnóstico e backup. Homologação operacional KPI bloqueada; manter produção e Enforcement inalterados.

### Lote único bloqueando KPI 4.9A — 03/12/2026 07h57

- [x] Diagnóstico somente leitura: 75 ciclos bloqueados, 1 lote distinto, último FIM 03/12 07:02:43, validacao.success=false, lote_apto_48b=false, exatamente 1 erro. Campos incluem concorrencia, verificacoes, snapshot_alterado_exemplos e plano_commit_snapshot. JSON íntegro na última linha. Causa específica ainda não lida; não inferir conflito de snapshot apenas pelo nome dos campos.
- [ ] Ler mensagem do erro e resumo de verificações/concorrência do último FIM, sem divulgar IDs, dados de OS ou credenciais. Revisar a função `kpiFase48A4ValidarUltimoLote20260914` conforme a regra identificada; preparar recuperação com backup e testes antes de qualquer escrita. Não excluir lote, limpar fila, alterar checkpoint, desativar gate ou reconstruir histórico. Produção permanece bloqueada.

### Causa imediata do bloqueio KPI identificada — 03/12/2026 12h16

- [x] Último FIM (12:02:43): 75/75 bloqueios na amostra, um lote distinto, erro único de classificação por ID_OS da fila não encontrado na BD. Não reproduzir identificadores operacionais no GitHub. Concorrência: novos itens não bloqueiam lote, 1302 itens para próximo lote, zero exemplos de snapshot alterado, verificacoes vazio. A causa imediata é a falha de resolução do ID na classificação; exclusão, alteração de ID e defeito de lookup ainda são hipóteses.
- [ ] Conferir ID exato/normalizado na BD, vínculos nas camadas derivadas e cabeçalhos das abas de fila/lote/snapshot/transação; revisar lookup e mecanismos existentes de cancelamento/reabertura segura. Se ausência confirmada, distinguir exclusão legítima de perda de dado; não recriar OS fictícia, não apagar fila ou manifesto, não burlar validações. Recuperar apenas com backup, trilha auditável, testes e autorização. 1302 itens não equivalem a falhas confirmadas. Produção e Enforcement permanecem inalterados.

### Auditoria de referência órfã KPI — 03/12/2026 12h23

- [x] Busca read-only: nenhuma referência exata/parcial na BD (11778 registros), KPI_EVENTOS (2851), KPI_EVENTOS_OS (3226), KPI_PARADAS (2788), checkpoint (10473) ou camadas HH/custo; uma referência exata em KPI_FILA_INCREMENTAL (1681 registros) e KPI_LOTE_ITENS (377). Cabeçalho ID_OS não localizado na BD; ausência normalizada na coluna real não comprovada. Não inferir exclusão definitiva.
- [x] Inventário: 14 lotes, 13 transações, KPI_REPAROS_INCREMENTAIS com 1 registro. Estruturas de fila, lote, itens, transação e checkpoint identificadas. Não assumir que a rotina de reparo seja adequada ao caso. Próximo passo: ler estados e tipo dos registros correspondentes, cabeçalhos BD/reparos, identificar mecanismo existente de reparo/cancelamento e lookup no backup privado GAS. Sem divulgar IDs reais, payload ou credenciais no GitHub.
- [ ] Antes de escrita: confirmar ausência pela coluna correta e motivo da ausência; revisar mecanismos de reparo e concorrência, backup consistente e plano de rollback; preservar snapshot, fila e histórico. Não executar reparos, resetar checkpoint, excluir linhas nem publicar produção nesta etapa.

### Estrutura do lote bloqueado e fila KPI — registro recebido em 04/12/2026

- [x] Diagnóstico read-only: cabeçalho BD `id os` (espaço, não underscore). Fila: 1681 itens, 1312 PENDENTE, 367 CONCLUIDO, 2 INCORPORADO_BASELINE. Referência problemática: NOVA_OS, origem registrarOS_, PENDENTE, zero tentativas. Lote CAPTURADO desde 22/09/2026 09:02:23, 10 itens capturados PENDENTE; outros 1302 itens aguardam próximo lote conforme log anterior. 13 lotes CONCLUIDO, 1 CAPTURADO; 13 transações CONCLUIDA, zero transações vinculadas ao lote bloqueado. Não comprova ausência de toda escrita lateral, mas não há commit registrado para esse lote.
- [x] Busca local identificou KPIFase0471RecuperacaoFila.js, KPIFase0473BatchShadow.js, KPIFase048A4SnapshotLote.js, KPIFase048B15ReparoPrimeiroCommit.js, KPIFase048BCommitTransacional.js, KPIFase049BWriterReplaceMerge.js. Reparos existentes aparentam estar ligados a transações; não executar sem leitura da implementação.
- [ ] Próximo gate: cruzar IDs normalizados da BD com toda fila pendente, itens capturados e vínculos operacionais; distinguir ausências e duplicidades, conferir histórico de exclusão/alteração; obter fontes privadas selecionadas para revisar estados, locks, snapshot e protocolo de recuperação. Preparar backup e teste offline antes de mutar. Não criar OS artificial, apagar fila/manifesto, modificar checkpoint ou contornar validação. Produção permanece pendente.

### Auditoria integral da fila KPI — 04/12/2026 12h53

- [x] Diagnóstico read-only com coluna real `id os` e normalização: BD 11778 linhas, 2930 IDs distintos não vazios; fila 1681, 1312 PENDENTE, 6 referências ausentes na BD, 1306 com correspondência única e zero pendentes com ID duplicado na BD. Lote aberto de 10 itens: 9 com correspondência única, 1 órfão (ordem 2); outras 5 referências órfãs fora do lote. Não inferir que ausência equivale a exclusão legítima nem que as 1306 correspondências são elegíveis para KPI. Discrepância global entre linhas e IDs distintos exige auditoria de vazios/duplicados e metodologia histórica; não preencher IDs automaticamente.
- [x] Usuário separou os seis módulos 4.7.1, 4.7.3, 4.8A4, 4.8B15, 4.8B e 4.9B em KRON-AUDITORIA-RECUPERACAO-KPI a partir do backup de 01/12. Recebida listagem de nomes/tamanhos, não o conteúdo dos arquivos. Aguardar fontes privadas revisadas quanto a credenciais, conferir compatibilidade com HEAD atual, e analisar recuperação de lote sem transação, quarentena auditável, locks, idempotência e teste offline. Investigar exclusão/alteração de OS e vínculos das seis referências antes de qualquer exclusão lógica. Não apagar registros, recriar OS fictícia, alterar checkpoint ou desativar validação. Nenhuma escrita operacional realizada. Produção bloqueada.

### Revisão de seis módulos GAS e pré-validação KPI — 04/12/2026

- [x] Seis módulos privados recebidos e analisados. 4.8B15 é reparo de alvo fixo do primeiro commit, inadequado ao lote atual. 4.8A4 captura todos os pendentes sem limite; 4.7.3 monta componentes com LINHA_BD_ATUAL e 4.9B relê BD por posição, risco de drift após exclusão. 4.7.1 usa dedupe de toda fila independentemente de status; quarentena futura necessita protocolo de reativação caso ID reapareça. Não inferir exclusão legítima.
- [x] Pacote local de pré-validação preparado: KRON_KPI_Preflight.gs (leitura apenas, nunca libera escrita), candidato 4.8A4 limitando captura a 25 itens, diff, testes e README. 14/14 testes Node simulados aprovados (10 diagnóstico, 4 captura). Limite provisório não medido em ambiente real. Não instalar candidato ainda; não corrige órfãos ou lote aberto e não valida matemática/writers reais. Não publicar fontes GAS privadas no GitHub.
- [ ] Executar somente KRON_KPI_preflightRecuperacao e analisar referências das seis OS na auditoria/checkpoint/eventos/paradas, integridade do snapshot e drift da baseline. Confirmar destinação das OS ausentes e identidade histórica inclusive sem ID, revisar 4.0/4.0 V1.1, 4.4 e rotina de exclusão, elaborar recuperação auditável/reentrada com backup, concorrência e rollback. Não apagar fila/manifesto, não simular conclusão, não restaurar OS fictícia, não executar consumidor manual, não ativar Enforcement ou publicar produção. Nenhuma escrita operacional realizada.

### Pré-validação real: drift de referências históricas — 04/12/2026 13h10

- [x] Preflight read-only executado: 11778 linhas não vazias BD, 2930 IDs exatos/normalizados únicos, 8848 sem ID. 1312 pendentes, 1306 com ID exato único, 6 órfãs com identidade/dedupe únicos e payload JSON válido, zero vínculos encontrados em auditoria/checkpoint/eventos_os/eventos/paradas. Lote capturado com 10 itens, 1 órfã, 0 transações.
- [x] Baseline KPI_EVENTOS_OS (3226): 15 ID confere, 528 ID diverge, zero linha ausente, 2683 sem ID (20 linha atual com ID, 2663 linha atual sem ID). 528/543 referências identificadas divergem. Coincidência ID ou ausência de ID não comprova conteúdo. Alerta REFERENCIAS_HISTORICAS_POR_LINHA_SUSPEITAS, liberado_para_escrita=false. Não implica que métricas históricas persistidas estejam incorretas, mas reprocessamento posicional é inseguro.
- [ ] Próximo gate: revisar funções originais de identidade histórica 4.0/4.0 V1.1, 4.7 consumidor shadow, 4.4 fila, detector/reconciliação e exclusão/edição. Resolver baseline por ID/chave histórica e comparar semântica, bloquear ambiguidade. Fingerprints 4.8B evento OS/auditoria incluem linha; checkpoint não. Testar em cópia e validar oráculo após revisão. Confirmar motivo das 6 ausências e preparar quarentena/reentrada e supersessão auditável do lote sem TX. Limite 25 ainda candidato; não instalar, não liberar consumidor, não alterar BD, fila, checkpoint ou baseline. Produção e Enforcement permanecem inalterados.

### Resolvedor de identidade histórica V2 — 04/12/2026

- [x] Dez módulos GAS recebidos. V1.1 usa IDOS para ID único entre válidas, HASHOS/IDCOLISAO com hash e ocorrência ordenada por linha, HASHAUD para auditoria. Consumidores 4.7/4.7.3/4.8A4/4.8B/4.9B reutilizam posições históricas; regenerar sufixos por subconjunto também pode alterar identidade. 4.4 e 4.7.1 deduplicam sem considerar status; reentrada de órfãos exige tratamento explícito. Nenhuma alteração funcional nos módulos originais.
- [x] KRON_KPI_Identidade.gs desenvolvido somente leitura: classificação global com motor original, chaves globais V1.1, resolução estrita por IDOS/HASHOS único, auditoria e vínculos compatíveis, bloqueio de ambiguidade, comparação informativa de fingerprint 4.8B com checkpoint, estimativa de contexto tocado pela fila, comparação leituras início/fim (não snapshot atômico). Nunca libera escrita. 17/17 testes Node com funções originais e mocks de Sheets/Utilities; 14 anteriores totalizam 31 testes de diagnóstico/candidato, não homologação matemática ou writers. Pacote privado KRON_KPI_IDENTIDADE_V2.zip entregue na conversa.
- [ ] Executar somente KRON_KPI_auditarIdentidadeV2, enviar JSON agregado; avaliar resolução e divergências, confirmar causa das seis ausências e estratégia de recuperação em cópia isolada. Revisar edição/exclusão, HEAD real, locks, rollback, chaves persistidas e paridade com oráculo. Não instalar candidato anterior de 25 itens, não executar consumidor/writers/reparo antigo, não modificar BD/fila/checkpoint, publicar produção ou ativar Enforcement. Último checkpoint Drive 04/12 13h10 anterior a este módulo; atualizar após resultado real.

### Identidade V2 real e diagnóstico V3 de AREA_ORIGINAL — 04/12/2026 15h45

- [x] V2 real: BD 11778, válidas motor 3596; baseline 3226, 97 resolvidas (82 movidas e 15 mesma linha), 3127 divergentes exclusivamente AREA_ORIGINAL, 1 HASH_AUSENTE_OU_ALTERADO, 1 CLASSIFICACAO_ALTERADA. Checkpoints das 97 iguais. Fila 1312, 369 VALIDA, 505 EXCLUIDA_TIPO, 364 EXCLUIDA_ATIVO_GENERICO, 63 REVISAR_AREA, 4 REVISAR_DURACAO_EXTREMA, 1 REVISAR_DURACAO_INVALIDA, 6 SEM_ID_EXATO_UNICO. 331 componentes, 9 chaves históricas tocadas, 0 não resolvidas no contexto estimado, 0 intervalos baseline inválidos. Leituras estáveis observadas, 72s, escrita não liberada. Não equivale a prova de commit ou de ausência de drift fora do contexto.
- [x] V3 independente somente leitura preserva critérios V2 e avalia AREA_ORIGINAL separadamente: equivalência lexical estrita de caixa/acentos/espaços, mesma área resolvida, checkpoint único compatível com fingerprint atual ou variante de área histórica, sem colisão de linha. Reporta pares, contagens e candidatas hipotéticas sem autorizar escrita; fingerprint 4.8B pode diferir de versão bootstrap. 26/26 testes Node (17 regressões e 9 novos) com módulos originais e mocks. Arquivos privados entregues na conversa, não publicados no GitHub.
- [ ] Executar somente KRON_KPI_auditarIdentidadeV3 e interpretar pares e fingerprints. Conferir fonte da materialização inicial de AREA_ORIGINAL, duas exceções históricas e origem das seis ausências; preparar teste em cópia com resolução por chave, paridade com oráculo, rollback e concorrência. Não instalar writers/candidato de limite, nem executar consumidor, alterar fila/BD/checkpoint, publicar produção ou ativar Enforcement. Último checkpoint Drive 04/12 13h10 anterior aos resultados V2/V3.

### Identidade V3 real e ensaio V4 — 04/12/2026 15h52

- [x] V3 real: 3127 divergências exclusivamente de acentuação (1287 MAN. ELETRICA -> MAN. ELÉTRICA; 1840 MAN. MECANICA -> MAN. MECÂNICA), todas com fingerprint de AREA_HISTORICA e correspondência única. 97 estritas + 3127 candidatas = 3224/3226, 99,94%; 2 exceções fora do contexto estimado da fila (HASH_AUSENTE_OU_ALTERADO, CLASSIFICACAO_ALTERADA). 9 chaves tocadas, nenhuma não resolvida, leituras estáveis observadas, 32s. 1312 pendentes, 1306 com correspondência, 369 válidas, 6 ausentes. Não autoriza escrita.
- [x] KRON_KPI_EnsaioV4.gs independente read-only: resolução global, equivalência de área restrita com fingerprint compatível, exigência de chave/checkpoint únicos para contexto tocado, comparação de até 25 e todas as referências presentes em memória com oráculo completo original 4.0 V1.1 e preflight 4.8A4. Preserva chaves, não muda fila nem propriedades; 6 ausências excluídas somente da simulação. 13/13 testes novos e 26/26 regressões V3 reexecutadas em Node com módulos originais e dados sintéticos. Lote parcial pode divergir do completo por sobreposição de itens posteriores, não equivale a falha do algoritmo. Sem teste de commit, rollback ou métricas oficiais. Limite 25 provisório.
- [ ] Executar somente KRON_KPI_ensaiarRecuperacaoV4, enviar JSON agregado. Avaliar paridade, leituras estáveis e plano; investigar as duas exceções e confirmar destino das seis OS ausentes. Preparar cópia isolada e testar writers, supersessão auditável, quarentena/reentrada, locks, rollback e idempotência. Não executar consumidor, candidato anterior, reparo antigo ou gravadores na produção; não ativar Enforcement. Último checkpoint Drive 04/12 13h10.

### Ensaio V4 real aprovado e laboratório V5 — 07/12/2026 09h10

- [x] Oráculo validado; leituras estáveis observadas, 79s, escrita não liberada. Lote 25: 7 válidas, 18 não válidas, 2 chaves históricas, 8 eventos, 7 paradas, 9 OS válidas comparadas. Total elegível: 1321 (373 válidas, 948 não válidas), 7 ausentes excluídas somente da simulação, total inferido 1328 pendentes NOVA_OS; 335 componentes e 9 chaves tocadas. Comparações de escopo e auditoria não válida sem divergências, faltantes, extras ou colisões. Plano estimado: 3194 eventos, 3116 paradas, 3599 EOS, 11793 auditoria, 11794 checkpoint. Não equivale a paridade integral dos indicadores ou homologação do writer. Uma nova ausência desde 04/12.
- [x] Risco adicional do rollback 4.9B reproduzido offline: restaura todos os backups de contexto mesmo antes de exclusão ou após exclusão parcial, duplicando registros com success=true. 3/3 testes de reprodução com função original e mocks; dois casos evidenciam falha, terceiro restaura cenário simples de exclusão integral. Não há evidência de ocorrência em produção.
- [x] Laboratório V5: módulo independente para criar nova planilha de valores e formatos numéricos com 15 abas, sem copiar scripts, gatilhos, fórmulas ou compartilhamento. 6/6 testes de cópia com mocks aprovados; não testado no GAS real. Verifica origem e destino por digest, não snapshot atômico. Não é backup integral e pode falhar por tempo/volume/permissão. Nenhum writer corrigido ou instalado. Checkpoint privado de 07/12 salvo no Jarvis Brain/SESSIONS e metadata verificada.
- [ ] Executar apenas KRON_KPI_criarLaboratorioV5 e verificar COPIA_VERIFICADA, origem_estavel e destino_verificado. Depois preparar writer isolado com resolução V4, materialização e validação de conteúdo, backup persistente, rollback idempotente por identidade, falhas parciais, reentrada/quarentena e supersessão de lote sem TX. Investigar sete ausências e duas exceções históricas. Não conectar laboratório a produção, Telegram ou Vercel. Não executar consumidores/writers na origem, alterar checkpoint ou Enforcement, publicar produção. Nenhuma escrita operacional efetuada.

### Laboratório V5 rejeitado e candidato V5.1 — 07/12/2026 09h21

- [x] Execução real V5 retornou COPIA_INCOMPLETA_NAO_USAR, divergência ou fórmula na BD, origem_alterada=false, escrita não liberada. Conector confirmou apenas duas abas (META e BD), estado COPIA_INVALIDA e igualdade de locale/fuso. Amostra read-only de 480 células: 70 valores numéricos internos divergentes, 292 formatos numéricos diferentes, nenhuma diferença de exibição ou fórmula no destino na amostra. Causa exata de todas as diferenças não comprovada. Não usar laboratório anterior nem inferir corrupção da origem.
- [x] Candidato V5.1 preparado em arquivo separado: API avançada Sheets v4, leitura de effectiveValue e formato numérico efetivo, gravação tipada ExtendedValue, números seriais sem conversão Date, strings literais, validação por bloco e revalidação integral de origem/destino, rejeição de fórmulas e erros efetivos, proteção de ID de origem e logs agregados sem conteúdo de células. 10/10 testes Node com mocks aprovados. Sem teste real da API; limite preventivo 250s, cotas/permissões e concorrência podem bloquear. Não é backup integral nem snapshot atômico. Não alterar compartilhamento.
- [ ] Adicionar serviço avançado Sheets se ausente e executar somente KRON_KPI_criarLaboratorioV51. Confirmar 15 abas de dados, COPIA_VERIFICADA, origem_estavel e destino_verificado. Se falhar, não repetir às cegas; analisar diagnóstico. Writers, rollback, quarentena/reentrada e tratamento das sete ausências continuam pendentes. Não executar consumidor, alterar origem ou publicar produção. Checkpoint Drive de 07/12 anterior a esta tentativa; atualizar após homologação da cópia.

### Laboratório V5.1 interrompido por memória e V5.2 retomável — 07/12/2026 13h25

- [x] Execução real V5.1: início 13:23:38, erro por falta de memória 13:25:17. Conector confirmou laboratório privado com apenas META e BD, estado EM_COPIA, zero abas verificadas. Não usar nenhuma cópia incompleta. Hipótese técnica: objetos de CellData e representações simultâneas de blocos de até 24 mil células; ponto exato da falha não identificado.
- [x] Candidato V5.2 separado: API Values.get UNFORMATTED_VALUE/SERIAL_NUMBER e Values.update RAW, blocos de até 10 mil células, limite preventivo de 8 blocos/65s por execução, manifesto persistente, revalidação por blocos, retomada manual na mesma cópia, UserProperties exclusiva para ponteiro do laboratório (não ScriptProperties). Sem gatilhos. Compara valores brutos, padrões numéricos, exibição, tipos getValues e ausência de fórmulas; não compara todo CellData. Apêndices de BD/fila ficam fora do recorte, demais mudanças dimensionais bloqueiam. 12/12 testes Node com mocks aprovados. Não é snapshot atômico nem backup integral; memória e formatos reais ainda não homologados.
- [ ] Instalar apenas KRON_KPI_LaboratorioV52.gs e executar KRON_KPI_continuarLaboratorioV52 duas vezes, validar logs LAB_INICIADO e primeira cópia parcial antes de prosseguir. Não usar V5/V5.1, não criar gatilho, não executar writers ou liberar produção. Se erro permanente, parar; se interrupção, avaliar último bloco registrado. Após conclusão, revalidar ensaio V4 no laboratório antes dos testes transacionais. Nenhuma escrita operacional realizada.

### Laboratório V5.2 rejeitado por formatos e candidato V5.3 — 07/12/2026 13h37

- [x] V5.2 inicializou em 13s, 93 blocos, 16 abas incluindo META, compartilhamento privado confirmado. Primeira cópia BD, 833 linhas, interrompida por COPIA_DIVERGENTE campos formatos, sem erro de memória. Estado COPIA_INVALIDA confirmado via conector. Não reutilizar.
- [x] Comparação read-only de 480 células: zero divergências de valores efetivos ou exibição; 63 diferenças de formato efetivo. 31 TEXT/@ ausentes no destino, 31 formatos ausentes na origem convertidos em NUMBER/General, 1 DATE/dd/MM/yyyy ausente no destino. Formatos explícitos coincidem com efetivos nos casos observados. Não extrapolar amostra.
- [x] Candidato V5.3: novo laboratório e UserProperties independente, mantém RAW e cópia retomável, máximo 6000 células por bloco, primeiro bloco piloto único, seguintes até 8/65s. Leitura API restrita a userEnteredFormat/effectiveFormat numberFormat; updateCells com máscara userEnteredFormat.numberFormat preserva tipo/padrão e limpa ausência explícita. Validação mantém raw, exibição, tipos, padrões Apps Script, formatos explícitos/efetivos e ausência de fórmulas. Diagnóstico até cinco coordenadas de divergência. 15/15 testes Node com mocks aprovados (12 regressões e 3 novos). API real ainda não homologada; não garante snapshot atômico nem backup integral.
- [ ] Instalar somente KRON_KPI_LaboratorioV53.gs, executar KRON_KPI_continuarLaboratorioV53 duas vezes, validar primeiro bloco antes de continuar. Não usar V5/V5.1/V5.2, não criar gatilhos, não executar writers/consumidores, não alterar origem ou publicar produção. Sete referências órfãs e rollback ainda pendentes. Nenhuma escrita operacional realizada.

### Laboratório V5.3: primeiro bloco real aprovado — 07/12/2026 13h46

- [x] Bloco piloto BD linhas 1–500 (6000 células) confirmado; 1/147 blocos copiados, 0/147 na segunda passagem de verificação, duração total reportada 25s, nenhuma divergência ou erro de memória reportado. Sem novas linhas fora do recorte em BD/fila nesse momento. Conector confirmou 16 abas e compartilhamento privado. Não equivale à homologação completa da cópia.
- [ ] Continuar a mesma função KRON_KPI_continuarLaboratorioV53, uma execução por vez, até completar cópia e verificação. Limite 8 blocos/65s checado entre blocos, não garantia de duração máxima. Se falha permanente, interromper; se interrupção retomável, avaliar log. Não alterar código ou ponteiro, criar gatilhos ou usar laboratório antes de COPIA_VERIFICADA. Revalidar ensaio V4 em cópia isolada e preparar writer/rollback antes de qualquer recuperação operacional. Nenhuma escrita na origem reportada; commit e produção permanecem bloqueados.

### Laboratório V5.3: BD copiada e 31 blocos confirmados — 07/12/2026 14h21

- [x] Retomadas reais confirmadas sem falhas nos registros fornecidos: 31/147 blocos COPIADO, 116 PENDENTE, 0 VERIFICADO na segunda passagem. Manifesto confirmado por conector. BD 24/24 blocos (11812 linhas incluindo cabeçalho), preventivas_ativos 1/1, KPI_EVENTOS 6/14. Estado EM_COPIA, fase COPIA, 16 abas. Última execução 8 blocos/60s; houve bloco de BD com 128s, limite de tempo checado apenas entre blocos. Sem novas linhas fora do recorte reportadas.
- [ ] Continuar V5.3 sem modificar código ou manifesto, uma execução por vez; parar em falha, transição para VERIFICACAO ou conclusão. Validação individual durante cópia não é segunda passagem integral nem snapshot atômico. Não executar consumidor/writers, não criar gatilhos ou publicar produção. Nenhuma escrita operacional reportada. Próximo gate: COPIA_VERIFICADA, ensaio V4 no laboratório isolado e homologação transacional.

### Laboratório V5.3: 100 blocos copiados — 07/12/2026 14h48

- [x] Manifesto confirmado por leitura independente: EM_COPIA, fase COPIA, 100/147 COPIADO, 47 PENDENTE, 0 VERIFICADO na segunda passagem. BD 24/24, preventivas_ativos 1/1, KPI_EVENTOS 14/14, KPI_PARADAS 12/12, KPI_EVENTOS_OS 12/12, KPI_AUDITORIA 37/48. Restantes: auditoria 11, checkpoint 21, fila 5, demais abas 10. Sem falhas reportadas; um registro enviado repetido e uma execução intermediária não enviada, sem impacto nos totais confirmados pelo manifesto. Última execução: seis blocos, 74s. Sem novas linhas fora do recorte reportadas.
- [ ] Continuar KRON_KPI_continuarLaboratorioV53 sem alterações, uma execução por vez, até transição VERIFICACAO; depois completar os 147 blocos da segunda passagem e confirmar COPIA_VERIFICADA. Não executar writers/consumidores, alterar manifesto, criar gatilhos nem publicar produção. Nenhuma escrita operacional reportada. Validação por blocos não constitui snapshot atômico nem backup integral.

### Laboratório V5.3: transferência integral e início da verificação — 07/12/2026 15h23

- [x] Manifesto confirmado por conector: 147/147 blocos copiados nas 15 abas de dados, 2 VERIFICADO e 145 COPIADO aguardando segunda passagem, estado EM_COPIA, fase VERIFICACAO. Primeiras 1000 linhas BD revalidadas, 71s na execução, sem novas linhas fora do recorte reportadas. Nenhuma escrita na origem reportada. Destino ainda não homologado.
- [ ] Continuar mesma função V5.3 até 147/147 VERIFICADO e COPIA_VERIFICADA. Interromper em falha; não editar manifesto, não executar writer/consumidor, não ativar gatilhos, enforcement ou publicação. Em seguida revalidar V4 com origem explicitamente isolada, testar transações/rollback e tratar ausências. Verificação por blocos não garante snapshot atômico; não substitui backup integral.

### Automação temporária da verificação V5.3 — 07/12/2026

- [x] Usuário autorizou acelerar a verificação. Complemento KRON_KPI_AutoV53.gs separado, sem substituir V5.3, vinculado ao laboratório existente e ponteiro UserProperties. Exige fase VERIFICACAO e 147 blocos copiados/verificados; gatilho único encadeado somente após progresso confirmado. Identidade do evento, UserLock e estado persistente evitam agendamentos duplicados; exclusão restrita ao handler próprio. Nenhum consumidor ou writer chamado. 15/15 testes Node com mocks aprovados; não homologado em gatilhos reais.
- [x] Limites preventivos por ativação: 30 min acumulados (checagem entre rodadas), 80 rodadas e 4h de validade. Intervalo solicitado 15s, execução real depende do Google. Falha interrompe cadeia; timeout fatal pode deixar estado EXECUTANDO sem próximo gatilho. Cotas compartilhadas com Telegram e demais rotinas, monitorar. Não alterar manifesto, ponteiro ou gatilhos existentes.
- [ ] Instalar somente complemento, executar KRON_KPI_iniciarAutomacaoV53 uma vez, confirmar AGENDADO e primeira rodada real. Consultar status, não executar V5.3 manualmente durante automação. Em erro ou pausa, analisar antes de reativar. Confirmar 147/147 VERIFICADO e COPIA_VERIFICADA, zero gatilhos próprios. Não publicar ou executar writers, nem ativar Enforcement. Nenhuma escrita operacional realizada; homologação transacional e recuperação de KPIs seguem pendentes.

### Verificação V5.3: automação agendada — 07/12/2026 15h34

- [x] Execução manual de KRON_KPI_iniciarAutomacaoV53 concluída: success=true, modo AGENDADO, 2/147 verificados, zero rodadas e zero segundos automáticos. Agendamento confirmado pelo retorno do usuário, ainda sem evidência de execução real do gatilho. Nenhuma autorização de commit.
- [ ] Consultar KRON_KPI_statusAutomacaoV53 após primeira rodada; não iniciar de novo nem executar V5.3 manualmente enquanto ativa. Em pausa/falha, avaliar motivo antes de retomar. Confirmar 147/147 e COPIA_VERIFICADA, ausência de gatilho próprio pendente, preservação do Telegram. Testes transacionais, tratamento das ausências e recuperação de KPIs continuam pendentes. Nenhuma publicação autorizada.

### V5.3 AUTO: primeira ativação pausada pelo limite preventivo — 07/12/2026 16h45

- [x] Status real informado pelo usuário: PAUSADO_LIMITE, success=true, 80/147 verificados, 22 rodadas, 1854 segundos acumulados, zero gatilhos próprios, motivo LIMITE_PREVENTIVO, problema_manifesto vazio, liberado_para_commit=false. Leitura independente anterior do manifesto confirmou 80 VERIFICADO e 67 COPIADO. Pausa esperada, não falha de dados. BD, preventivas, eventos, paradas e eventos_OS integralmente revalidados, auditoria 17/48.
- [ ] Reativar a mesma função KRON_KPI_iniciarAutomacaoV53 somente após conferir cotas e execuções recentes do Telegram e demais rotinas. Código reinicia contadores da ativação, não manifesto; preservar os 80 blocos. Limite interno por ativação não reinicia cotas reais do Google. Não alterar código, ponteiro ou dados; confirmar 147/147 e COPIA_VERIFICADA antes do ensaio isolado. Nenhum commit operacional/publicação autorizado.

### Gate adicional — Auditoria e saneamento integral do banco de dados (08/12/2026)

- [ ] Solicitação do usuário: após concluir a verificação do laboratório V5.3, auditar 100% das abas do banco oficial, não apenas OS/KPI, antes das novas implantações. Iniciar por inventário somente leitura; não interromper automação V5.3 nem alterar a origem durante a homologação. A limpeza que afete o recorte do laboratório deve aguardar a recuperação KPI ou exigir novo baseline validado.
- [ ] Inventariar nome, finalidade, proprietário lógico, registros, células usadas/alocadas, fórmulas, duplicidades, dados de teste, retenção e dependências diretas/indiretas em GAS HEAD e versão efetivamente publicada, frontend, Telegram, APIs, gatilhos, propriedades, intervalos nomeados e referências externas. Não classificar uma aba apenas por nome, idade, tamanho ou ausência de uso recente. Distinguir evidência de inferência e dependências desconhecidas.
- [ ] Entregar catálogo/dicionário de dados e matriz de decisão por aba: manter, otimizar, arquivar, revisar ou candidata à exclusão; justificar com evidências, risco, economia estimada, dependências, teste e plano de restauração. Preservar históricos, auditoria, transações, checkpoints, permissões e rastreabilidade necessária; respeitar retenção aplicável e dados sensíveis.
- [ ] Antes de qualquer mudança destrutiva: backup integral verificável e teste de restauração, ensaio em cópia isolada, aprovação explícita do usuário por lista de mudanças, janela controlada, validação de integridade e regressão (OS, KPIs, preventivas, Telegram, lubrificação, obras, NF, serviços, autenticação e integrações). Não excluir automaticamente abas, registros ou colunas. Medir redução real de células alocadas e desempenho antes/depois.
- [ ] Finalizar relatório de saneamento e atualizar documentação/continuidade privada; manter produção e Enforcement 6.3B bloqueados até gates pertinentes e autorização explícita. Nenhuma limpeza ou alteração de dados realizada ao registrar este plano.

### Auditoria geral preliminar e segunda ativação V5.3 — 08/12/2026

- [x] V5.3 AUTO reagendada às 07h36 a partir de 80/147. Consulta posterior ao manifesto confirmou 108 VERIFICADO, 39 COPIADO, fase VERIFICACAO, estado EM_COPIA. Auditoria em 45/48; BD, preventivas, eventos, paradas e eventos_OS integralmente revalidados. Estado interno do gatilho/cota não consultado.
- [x] Inventário somente leitura antecipado a pedido do usuário: 85 abas na origem oficial, metadados e amostras iniciais consultados, soma de dimensões de grade reportada 14.717.871 células (não ocupação real; reconfirmar via Apps Script). KPI_MAO_OBRA_DIA reporta 379.744 x 26; amostra A:L com conteúdo nas linhas 1000–1002 e sem conteúdo nas linhas 100000–100002, 300000–300002 e 379742–379744. Indício de excesso de grade, não prova de intervalo integral vazio.
- [x] Relatório preliminar e catálogo Markdown preparados, cruzando referências literais de 10 arquivos KPI disponibilizados. Classificação provisória: 35 manter, 7 otimizar, 9 avaliar arquivamento, 34 revisar. Nenhuma exclusão liberada. Preservar KPI_SIM_EVENTOS_VALIDADOS_V5 e KPI_SIM_PENDENCIAS_V5, referenciadas pelo motor histórico.
- [ ] Completar verificação V5.3 e recuperação KPI; validar ocupação real, dependências dinâmicas, HEAD/deployment efetivo e demais módulos, backups/restauração e plano de saneamento aprovado. Nenhuma alteração na planilha oficial, nem publicação ou enforcement autorizados. Inventário não é auditoria definitiva.

### Laboratório V5.3: verificação integral concluída — 08/12/2026

- [x] Consulta independente ao manifesto confirmou estado COPIA_VERIFICADA, fase VERIFICACAO, 147/147 blocos VERIFICADO nas 15 abas de dados, zero blocos pendentes. Segunda ativação avançou de 80 a 147 blocos. BD, preventivas, eventos, paradas, eventos_OS, auditoria, checkpoint, fila, lotes, itens, transações, backups, simulações e reparos revalidados.
- [ ] Confirmar status final da automação e zero gatilhos próprios por KRON_KPI_statusAutomacaoV53. Não reiniciar a cópia nem automação. Não confundir verificação do recorte por blocos com snapshot atômico ou backup integral. Nenhuma autorização de escrita operacional.
- [ ] Preservar laboratório validado e preparar ensaio V4 com isolamento e guarda explícita de destino, tratar referências órfãs, validar writer e rollback antes de recuperação produtiva. Auditoria geral e saneamento seguem gate próprio, sem exclusões antes de backup e aprovação. Enforcement 6.3B e publicação continuam bloqueados.

### Ensaio V4.1 isolado sobre laboratório V5.3 — 08/12/2026

- [x] Usuário conferiu relatório preliminar de auditoria geral e autorizou avanço para próximos passos; não equivale a autorizar exclusões ou deploy. Laboratório V5.3 já confirmado COPIA_VERIFICADA, 147/147.
- [x] Candidato privado KRON_KPI_EnsaioLabV41.gs e pacote preparados para NOVO projeto Apps Script separado. Dependências alcançáveis do V4 extraídas de seis módulos originais fornecidos; três seletores direcionados à fachada de leitura exclusiva do laboratório. Não contém ID da origem oficial, writers, rotinas de gatilho ou propriedades. Verifica identidade, manifesto, cobertura de grades e estabilidade. 25/25 testes locais (13 regressões V4 + 12 novos de isolamento/integridade); sintaxe Node e ZIP validados. Arquivos privados não publicados no repositório.
- [ ] Confirmar status final da automação V5.3 (CONCLUIDO, zero gatilhos próprios) se ainda não confirmado. Executar somente KRON_KPI_ensaiarLaboratorioV41 no novo projeto e obter log. Exigir oráculo validado, ambos ensaios aptos, leituras e manifesto estáveis. Não presume paridade com HEAD atual, não revalida os 147 hashes e não comprova rollback ou gravação. Referências órfãs permanecem intactas, excluídas apenas da simulação. Preservar laboratório e preparar cópia de trabalho para testes transacionais após ensaio real. Nenhuma autorização de escrita operacional, publicação, enforcement ou saneamento destrutivo.

### Ensaio V4.1 aprovado e piloto transacional V4.2 preparado — 08/12/2026 12h12

- [x] Ensaio real V4.1 em laboratório V5.3 isolado: 59s, oráculo validado, leituras/manifesto estáveis, origem não acessada. Lote piloto 25 (7 válidas, 18 não válidas), todas elegíveis 1339 (373 válidas, 966 não válidas), sete referências órfãs excluídas apenas da simulação. 335 componentes, nove chaves baseline tocadas. Comparações completas 351 eventos, 335 paradas, 382 OS válidas, 966 auditorias não válidas sem faltantes, extras, divergências ou colisões no escopo. Baseline 97 estritas, 3127 candidatas lexicais, duas restantes. Totais projetados 3194 eventos, 3116 paradas, 3599 eventos_OS, 11811 auditoria, 11812 checkpoint; não equivalem a falhas confirmadas nem valores finais dos KPIs.
- [x] Candidato privado KRON_KPI_PilotoTxV42.gs preparado para o projeto separado V41; revalida ensaio, captura 25 itens, confere escopo por chaves/intervalos, materializa com helpers originais 4.8B, cria cópia nativa de trabalho exclusiva, confere hashes de exibição das dez abas lidas. Teste atômico batchUpdate em seis abas, rejeição proposital, aplicação e inversão de alterações com marcador no mesmo batch e backup de valores exatos das linhas afetadas em memória. Guarda bloqueia origem e lab certificado. 12/12 testes locais com mocks aprovados, sintaxe e ZIP verificados. Nenhuma mutação real executada por assistente; não publicar fontes privadas.
- [ ] Confirmar encerramento V53 AUTO (zero gatilhos próprios); adicionar serviço Sheets v4 no projeto separado e executar KRON_KPI_testarTransacaoLabV42. Exigir rejeição atômica, commit e rollback confirmados; em falha ou timeout, preservar cópia e não repetir cegamente. Piloto não integra lotes, transações e backup legados, não prova recuperação após timeout fatal, idempotência persistente, concorrência, formatação completa ou paridade com HEAD. Ainda tratar sete órfãs, duas exceções, lote bloqueado e homologar recuperação integral. Produção/Enforcement permanecem bloqueados. Auditoria/saneamento não autoriza exclusões.

### Piloto V4.2 bloqueado no rollback; diagnóstico V4.3 — 08/12/2026 12h25

- [x] Log real: rejeição detectada, retorno de commit OK, fase ROLLBACK, ROLLBACK_DIVERGENTE, rollback_confirmado=false, 112s. Origem e laboratório certificado não alterados segundo log. Cópia de trabalho preservada, sem repetir piloto. Não confundir retorno de chamada com verificação integral do commit.
- [x] Inspeção independente: marcador REVERTIDO, dimensões das seis tabelas idênticas às do laboratório certificado, locale/fuso iguais. Comparação de valores não formatados da fila integral (1716 x 14, normalizando ausências como vazio): zero diferenças. Restante da restauração não confirmado. Código V42 não informou tabela/célula da divergência; causa anterior indeterminada.
- [x] Diagnóstico privado V4.3 somente leitura preparado, compara valores tipados, exibição, padrões numéricos e fórmulas em blocos das seis grades; informa contagem e coordenadas sem valores de dados. Oito testes unitários do comparador aprovados; não homologado na API real. Não é novo writer nem corrige cópia.
- [ ] Executar apenas KRON_KPI_diagnosticarRollbackV43 no projeto separado, analisar log, preservar cópias e investigar divergências antes de nova tentativa. Mesmo equivalência atual não comprova causa histórica ou rollback após interrupção fatal. Produção, saneamento destrutivo e Enforcement 6.3B permanecem bloqueados.

### V4.3: equivalência do rollback confirmada e piloto V4.4 — 08/12/2026 12h32

- [x] Log V4.3 real: 72s, ROLLBACK_ESTADO_ATUAL_EQUIVALENTE, seis grades (31531 linhas incluindo cabeçalhos), zero diferenças em valores tipados, exibição, padrões numéricos e fórmulas; dimensões iguais. Origem oficial não acessada, planilhas não alteradas. Causa da falha imediata V4.2 permanece indeterminada; cache/leitura desatualizada é hipótese, não diagnóstico comprovado. Commit V4.2 ainda não validado integralmente.
- [x] Candidato privado V4.4 deriva do V4.2, preserva lote de 25 e cria nova cópia de trabalho privada. Separa envio de commit, verificação do commit/inversão e verificação de rollback em três execuções. Diário de inversão com hash na META do clone, ponteiro UserProperties exclusivo; marcador no mesmo batch. Valida destino e escopo do diário, bloqueia repetição de commit/rollback incerto e preserva divergências para análise. 14/14 testes Node com mocks aprovados, sintaxe e ZIP conferidos. Não depende de releitura pós-gravação na mesma execução para confirmar commit ou rollback. Ainda não homologado na API real; não é writer produtivo nem protege contra colaboradores concorrentes.
- [ ] Instalar V4.4 somente no projeto isolado V41; executar KRON_KPI_continuarPilotoTxV44 até três vezes, uma por vez, avançando apenas nos modos de sucesso previstos. Em erro, não repetir cegamente nem limpar diário/ponteiro. Exigir PILOTO_TX_V44_APROVADO_REVERTIDO. Preservar base certificada e cópias anteriores. Ainda tratar lote bloqueado, sete órfãs, duas exceções de baseline, integração transacional/backup, recuperação integral e homologação de KPIs, segurança e saneamento. Produção e Enforcement 6.3B continuam bloqueados.

### Piloto V4.4 aprovado e preparação isolada da fila V4.5 — 08/12/2026 12h56

- [x] Três execuções V4.4 reais aprovadas: 153s, 8s, 47s. Rejeição atômica, commit e rollback confirmados em execuções distintas, sem divergências reportadas; formatos e fórmulas conferidos. Origem e laboratório V5.3 preservados segundo log; marcador REVERTIDO confirmado pelo conector. Causa histórica da falha V4.2 não comprovada. Não equivale a homologação de writer produtivo, concorrência ou interrupção fatal.
- [x] Leitura independente do recorte V5.3: fila 1715 registros (1346 PENDENTE, 367 CONCLUIDO, 2 INCORPORADO_BASELINE), sete PENDENTE NOVA_OS sem ID_OS na BD. 13 lotes concluídos e um CAPTURADO com dez itens (9 presentes e 1 ausente na BD), sem transação associada; transações existentes CONCLUIDA. Não comprova motivo da ausência, nem autoriza exclusão.
- [x] Candidato privado V4.5 preparado, novo clone exclusivo, duas execuções, 12/12 testes unitários Node aprovados e ZIP/sintaxe verificados. Usa estados legados REVISAR para sete órfãs e ERRO para encerrar lote antigo sem TX; preserva histórico e itens. Prechecks de identidade, unicidade, vestígios nas tabelas de auditoria/checkpoint/eventos_OS e ausência de TX pendente. Batch de 16 alterações de células e um marcador; segunda execução verifica exibição de oito tabelas. Não chama consumidor, não comprova todos os tipos/formatos, reentrada ou segurança concorrente. Não publicar fontes ou IDs privados.
- [ ] Executar KRON_KPI_prepararFilaLabV45 somente no projeto isolado V41; avançar para segunda execução somente em sucesso previsto. Exigir FILA_LAB_V45_PREPARADA, 1339 pendentes, sete em revisão, lote encerrado e dez itens preservados, zero divergências. Não repetir cegamente em falha, não apagar cópias ou ponteiros. Próximo: integrar writer, lotes, transações, backups, idempotência e reentrada de órfãs; homologar recuperação integral e KPIs; auditar recorte atualizado antes de produção. Saneamento e publicação permanecem bloqueados, Enforcement OFF.

### V4.5 aprovada; recuperação integral experimental V4.6 — 08/12/2026 13h17

- [x] V4.5 real: preparação 43s, validação 21s, FILA_LAB_V45_PREPARADA, 1339 pendentes, sete em REVISAR, um lote antigo ERRO, dez itens preservados e nove elegíveis; zero divergências. Conector confirmou marcador APLICADO, estados e preservação da fila/lotes/itens. Não repetir V45; preservar cópia.
- [x] Candidato privado V46 criado a partir do planejador V44 e helpers V44/V45, com revalidação do oráculo V41 e do estado V45. Captura todas as 1339 pendências e materializa plano por chaves/escopo. Inclui atualização experimental de nove checkpoints históricos tocados (além de 1339 novos, sem alterar total projetado), por coerência de fingerprint/linha após atualização da auditoria. Não homologado para produção; contador de checkpoint da TX experimental inclui os nove registros atualizados, detalhados em JSON.
- [x] Três execuções separadas: preparar novo clone privado V45, persistir diário/hash, medir batch; verificar snapshots e enviar um único batch com dez tabelas (eventos/paradas/eventos_OS/auditoria/checkpoint/fila/lote/itens/TX/referência de backup) e marcador atômico; conferir hashes tipados de 15 abas, formatos numéricos antigos e fórmulas, exibição das não modificadas e V45 intacta. Proteção ENVIO_INICIADO contra replay cego; limite experimental 5 MiB/250 operações. Google recomenda 2 MB, timeout 180s; conferir bytes reais antes de envio. Backup é referência ao snapshot V45, NÃO compatível com rollback legado; não há restauração integral real homologada, concorrência, interrupção fatal nem paridade HEAD. 14/14 testes Node simulados, contagens sintéticas integrais/colunas reduzidas, sintaxe e ZIP verificados. Nenhum dado real gravado pela preparação do candidato.
- [ ] Instalar somente V46 no projeto isolado V41. Executar KRON_KPI_continuarRecuperacaoLabV46 uma vez e enviar resultado PLANO_INTEGRAL_V46_PREPARADO com bytes; só depois decidir envio. Em falha preservar diário/clone/ponteiro, não repetir cegamente. Exigir confirmação final independente: 1339 processadas, sete em revisão, zero pendentes no recorte, totais 3194/3116/3599/11811/11812. Depois validar KPIs reais e integração/rollback integral, duas exceções históricas, órfãs/reentrada, concorrência, recorte atualizado, backup integral, segurança e saneamento. Produção, publicação, exclusões e Enforcement 6.3B permanecem bloqueados.

### V4.6 bloqueada por tamanho; staging atômico experimental V4.7 — 08/12/2026 13h41

- [x] V4.6 real: plano validado, clone criado, MATERIALIZAR_BATCH, erro exato LIMITE_BATCH_LAB, 196s. Fonte conferida: erro sem sufixo após validação de escopo e máximo 250 operações corresponde a JSON superior a 5 MiB; bytes reais não registrados. Conector confirmou 16 abas, EM_PREPARACAO, sem diário, fila 1339 PENDENTE, 7 REVISAR, 367 CONCLUIDO, 2 INCORPORADO_BASELINE. Não repetir V46 nem aumentar limite.
- [x] Suplemento privado V47 preparado, mantém V46 intacta e reaproveita exclusivamente clone bloqueado. Revalida ponteiro, identidade, privacidade, escopo e V45; mede bytes reais, compacta diário com gzip/base64 e hash. Carrega valores RAW em aba auxiliar em partes <=1,5 MB com cursor; prova real de CopyPaste PASTE_VALUES (texto com zeros à esquerda, literal =, número, booleano, vazio sobre célula preenchida). Revalidação independente de todos os valores da stage e ausência de fórmulas, snapshots e commit único compacto com appendDimension/copyPaste e marcador atômico. Verificação independente das 15 abas e V45. 12/12 testes Node com mocks, incluindo sintético >5 MiB, sintaxe e ZIP validados. Não testado na API real; timeout, concorrência e rollback integral não comprovados. Nenhuma modificação de dados realizada ao preparar o candidato.
- [ ] Instalar apenas KRON_KPI_StageLabV47.gs no projeto isolado V41 com V44/V45/V46 existentes. Executar KRON_KPI_continuarStageLabV47 uma vez e enviar PLANO_STAGE_V47_PREPARADO com bytes_original, bytes_final, operacoes, partes_stage. Conferir antes de avançar; preservar clone, diário, ponteiros. Próximas etapas: carregar e provar stage, enviar commit somente após validação, confirmar recuperação independente. Em falha não repetir cegamente. V53/V45 e origem oficial permanecem protegidas; produção, saneamento destrutivo e Enforcement OFF.

## Gate D — Publicação [PENDENTE]
- [ ] Backup/tag do estado atualmente publicado e rollback testado
- [ ] Aprovação explícita da versão e do plano de lançamento
- [ ] Deploy controlado de produção da Vercel, após gates A/B/C pertinentes
- [ ] Smoke tests pós-deploy: autenticação, telas críticas, consulta, ações autorizadas/negadas
- [ ] Monitoramento inicial, com critério de rollback para falhas de autenticação, leituras ou gravação

## Como o 6.3B funciona (especificação histórica)
- Implementado no Apps Script, ligado/desligado por Script Properties.
- Quando ligado: rotas mapeadas sem token, com token inválido/expirado ou com perfil sem permissão são bloqueadas.
- Rotas permitidas passam.
- O desenho original usava **fail-open + log** para rotas não mapeadas enquanto `unmapped_fail_closed=false`; portanto ativar o enforcement **não garante bloquear rotas não mapeadas**.
- Estado histórico em 2026-09-19: `enforcement_ativo=false`, `unmapped_fail_closed=false`. **Estado visto em 26/11/2026 na configuração do projeto INDUSTRIA:** Enforcement `NAO` e `unmapped_fail_closed` `SIM` — não inferir que proteção esteja ativa.
- Risco observado na telemetria Shadow: chamadas reais sem token; ativação prematura poderia interromper a operação.

Referências: memorial histórico `MEMORIAL_COMPLETO_CONTROLE_MANUTENCAO_INDUSTRIAL_20260924.md`, seção 17; `docs/PLANO_INTEGRACAO_API.md`; `docs/auth62-revogacao-homologacao.md`.

Este arquivo registra somente os gates comprovados por logs recebidos. Testes locais e Preview Ready não substituem homologação visual, smoke tests reais nem auditoria do GAS publicado. O KRON 1.0 ainda não está aprovado para produção.
