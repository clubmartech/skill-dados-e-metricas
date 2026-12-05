# Contexto do projeto — campos usados por `dados-e-metricas`

Lidos de `CONTEXTO-DO-PROJETO.md` (ou do caminho em `CONTEXTO_PROJETO`). Modelo completo em `_contrato/CONTEXTO-DO-PROJETO.modelo.md`. Campo ausente: pergunte só o que a tarefa atual exige e ofereça gravar. Nunca grave credencial aqui.

| Campo | Para que serve aqui | Exemplo neutro | Obrigatório? |
| --- | --- | --- | --- |
| `dados.analytics` | ferramenta de analytics e o vocabulário de canais | GA4, Matomo, Plausible | sim |
| `dados.tag_manager` | como as tags são instaladas (pode haver mais de um caminho) | Google Tag Manager; server-side; plugin | recomendado |
| `dados.metricas_norte` | 1 a 3 métricas que decidem; sem elas o relatório vira ornamento | "oportunidades criadas; receita nova" | sim |
| `dados.padrao_utm` | registro de campanhas, para ler canal e campanha | planilha de campanhas | recomendado |
| `dados.warehouse` | data warehouse onde há views e séries (e custo por consulta) | BigQuery; Snowflake; Postgres; nenhum | recomendado |
| `dados.views_e_documentacao` | onde estão as views, queries agendadas e a documentação de qualidade; **leia antes de escrever SQL novo** | `docs/dados/INDICE.md` | recomendado |
| `dados.conversao_instrumentada` | o evento de conversão (venda, não só lead) existe e como se chama; define até onde a previsão vai | "purchase no checkout; lead no formulário" | recomendado |
| `mercado.jurisdicao_privacidade` | consentimento e Consent Mode afetam o que chega ao analytics | GDPR | recomendado |
| `mercado.fuso`, `mercado.moeda` | fuso e moeda das comparações entre analytics, anúncios e vendas | Europe/Lisbon; EUR | recomendado |
| `canais.ativos` | canais cuja leitura exige ressalva (mensagem, e-mail em app, comunidade) | e-mail, WhatsApp, LinkedIn | opcional |
| `operacao.regras_do_projeto` | guardrails de produção (criar view, mexer em tag, exportar dado) | `regras.md` | opcional |

## Sem o campo

- Sem `dados.analytics`: pergunte qual ferramenta; assuma GA4 só dizendo que assumiu.
- Sem `dados.views_e_documentacao`: antes de escrever SQL novo, liste o que existe (`bq ls`/catálogo do warehouse) e pergunte se há documentação.
- Sem `dados.metricas_norte`: não monte painel; pergunte qual decisão o número serve.
- Sem `dados.conversao_instrumentada`: previsão de venda e atribuição por receita **não são respondíveis**; entregue descritivo e diagnóstico e diga o que falta instrumentar.

## Como o projeto usa a skill (a preencher)

### O projeto de dados: pare e leia isto primeiro

Se o projeto tem um repositório ou pasta de dados documentada (tabelas base, queries agendadas, views nomeadas, análise de qualidade, validação), a ordem de leitura é: guia de início → README → índice da documentação. A estrutura típica e as views que costumam existir:

| View (exemplos de nome) | Responde |
| --- | --- |
| sessões, usuários, pageviews, eventos | base transacional do analytics |
| leads, formulários | captura e envio de formulário |
| aquisição diária, métricas diárias | séries agregadas por dia |
| desempenho de páginas | desempenho por página |
| jornada de conversão | caminho até a conversão |
| coorte de retenção | retenção por coorte |
| atribuição | atribuição por canal |

**Antes de escrever qualquer SQL novo:** procure a view que já responde. Antes de criar métrica nova: veja se está na série diária.

### Credencial

Chave de conta de serviço (`*.json`) encontrada em pasta compartilhada é **segredo exposto**: não leia, não copie, não use; é pendência de `governanca-e-privacidade`. Autentique com a sua própria conta:

```bash
gcloud auth application-default login
bq --project_id=<projeto> query --use_legacy_sql=false --max_rows=50 'SELECT ...'
bq ls <projeto>:<dataset_do_analytics> | head
```

Query em warehouse cobrado por byte **custa por byte lido**. Sempre filtre a partição de data e use `LIMIT` na exploração. `SELECT *` numa tabela de eventos é a forma mais rápida de gastar dinheiro sem aprender nada.

### GA4 e GTM

Referência técnica: skills de GA4 e GTM (eventos recomendados, dimensões personalizadas, Measurement Protocol, DebugView, integração com GTM, export para o warehouse, privacidade), a skill de plano de medição e [`padrao-de-utm`](../../padrao-de-utm/SKILL.md) para padronizar campanha. Containers do Tag Manager e exports de terceiros que estejam na pasta do projeto "por precaução" **não** são a configuração própria: confira o ID do contêiner na página publicada antes de usá-los como referência. Mudanças recentes que alteram leitura de medição: [`mudancas-de-plataforma.md`](mudancas-de-plataforma.md). Higiene de medição antes de confiar em qualquer número: skill de detecção de vazamento de tracking. Consentimento (Consent Mode ou equivalente) afeta o que chega ao analytics: `governanca-e-privacidade`.

### Atribuição e por que os números nunca batem

Skills de apoio: modelagem de atribuição (first/last/linear/time-decay/posição/data-driven/Markov), atribuição multiplataforma (diagnóstico de divergência entre plataforma e base própria) e teste de incrementalidade (geo holdout, ghost ads: o único jeito de medir causa).

A jornada real do projeto pode passar por etapas que o analytics vê mal (ferramenta gratuita → conteúdo → compra; ou mensagem → site). Qualquer leitura de canal precisa dizer isso.

### Métrica certa: exemplo

Um glossário com centenas de milhares de impressões e CTR de 0,09% é o exemplo clássico: quem olha impressão comemora, quem olha clique vê o problema, quem olha o que acontece **depois** do clique descobre a oportunidade real. Procure o equivalente no seu relatório de busca.

### Regras de casa a adotar

- Métrica sem dono e sem decisão associada não entra no relatório.
- Métrica que vira meta (quando a métrica vira alvo, deixa de medir): impressões, número de posts e palavras publicadas viram alvo e param de medir qualidade.
- Toda comparação declara janela e base; diga a incerteza.

### Guard-rails

Consultar, ler view e montar relatório: livre. **Criar/alterar view, tabela ou scheduled query, mexer em tag ou analytics de produção, exportar dado para fora: pergunte antes** (`operacao.regras_do_projeto`). Não envie dado com identificador pessoal para ferramenta externa.
