# Mudanças de plataforma que alteram a leitura de medição

Referência da skill `dados-e-metricas`. São mudanças públicas de plataforma (fim de 2026) que mudam o que o número significa. **Não são fatos do seu projeto**: confira o estado real da sua propriedade e instalação antes de agir, e verifique a data e o texto atuais na documentação oficial.

## Google tag vira contêiner do Tag Manager (prazo anunciado: janeiro de 2027)

As notas de versão do Google Tag Manager registraram a unificação: cada Google tag passa a ser um contêiner do Tag Manager; snippets novos saem **sem `gtag('config')`** (a inicialização vai para os gatilhos de inicialização do GTM); permissões do contêiner passam a valer no Tag Assistant; e **instalações não suportadas recebem a atualização em janeiro de 2027**. Não suportada, segundo a ajuda do Google, é usar o snippet do GTM (`gtm.js`) com ID de tag do Google (G-, AW-, DC-) junto de `gtag('config')`. Desde outubro de 2026 os contêineres `gtm.js` inicializam no carregamento e os `gtag('config')` aparecem no dataLayer como evento `gtag.config`: gatilho de evento personalizado com curinga pode disparar tag por isso.

**O que conferir na sua instalação (WordPress com plugin do Google, GTM manual, etc.):**

1. Se o contêiner GTM **e** um snippet `gtag.js` (por exemplo injetado por plugin) existem juntos na mesma página, e se o GTM também dispara a tag do Google Ads com o mesmo ID `AW-`: dois caminhos contam a conversão em dobro e distorcem CPA e ROAS.
2. Se o snippet do plugin muda quando ele adotar o formato novo.
3. Gatilhos com curinga no GTM que reajam a `gtag.config`.

Decisão-alvo: cada evento sai por **um** caminho só; registre a data de qualquer troca e compare conversões antes e depois. Mexer no GTM ou no plugin de produção: pergunte antes.

## Safari e beacon no `pagehide`

Uma versão de teste do Safari (Technology Preview 257) corrigiu a perda de beacons enviados no `pagehide` quando a página fecha e o processo encerra. Sem data para o Safari estável nem medida de impacto. Evento de saída (tempo de visita, último passo) pode estar subcontado no Safari: guarde linha de base Safari × Chrome desses eventos e anote a data em que a correção chegar ao estável, para não ler a alta como mudança de comportamento.

## Orçamento entre canais do GA4

Os planos de orçamento ganharam dimensões de agrupamento de origem e plataforma de origem (e, em alpha, plataforma por tipo de campanha); a plataforma de origem sai de origem + mídia, e mídia não paga vira "Unlabeled": **UTM mal escrita muda a linha em que o canal aparece no plano**. O modelo baseado em atribuição orientada por dados pede 1 ano de dados de ao menos dois canais (Google e não Google), só conversão web, custo importado com moeda. O resultado é estimativa para hipótese de redistribuição, não decisão. Pré-requisito: UTM no padrão de [`padrao-de-utm`](../../padrao-de-utm/SKILL.md) e custo de plataformas não Google importado com moeda (confira o estado na propriedade antes de usar o plano).
