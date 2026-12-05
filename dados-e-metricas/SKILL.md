---
name: dados-e-metricas
description: >-
  Dados, métricas e performance: consultar o que já existe (views, queries, painéis) antes de
  construir de novo, GA4 e GTM, atribuição e por que os números não batem, as quatro camadas de
  análise, métrica que não vira vaidade, relatório com janela, base e incerteza. Use para
  "quantos", "qual o número", "KPI", "dashboard", "BigQuery", "GA4", "GTM", "conversão",
  "atribuição", "de onde vem o tráfego", "os números não batem", "cohort", "SQL", "análise
  preditiva". NÃO use para Search Console e keyword (`seo-e-geo`), processo do funil
  (`operacoes-marketing`) nem governança do dado (`governanca-e-privacidade`).
license: MIT
metadata:
  author: "Dionatha Rodrigues - Club Martech"
---

<!-- INTERFACE:BEGIN -->
## Interface de entrada e passagem

Consulte [o contrato desta skill](references/interface.md) quando precisar escolher contexto, formato ou encaminhar o resultado. Ele define entrada, saída, limites e relações; o método específico continua abaixo.
<!-- INTERFACE:END -->

## Antes de começar: contexto do projeto

Esta skill se adapta ao seu negócio pelo arquivo de contexto do projeto (`CONTEXTO-DO-PROJETO.md` na raiz do projeto, ou o caminho em `CONTEXTO_PROJETO`). Campos que ela usa: `dados.analytics`, `dados.tag_manager`, `dados.metricas_norte`, `dados.padrao_utm`, `dados.warehouse`, `dados.views_e_documentacao`, `dados.conversao_instrumentada`, `mercado.jurisdicao_privacidade`, `mercado.fuso`, `mercado.moeda`, `canais.ativos`, `operacao.regras_do_projeto`.
Se o arquivo não existir ou faltar um campo necessário, pergunte ao usuário só o que faltar para a tarefa atual e ofereça gravar no arquivo (modelo em `references/contexto-do-projeto.md`). Nunca invente valores.

# Dados e métricas — o que já existe antes de construir de novo

O erro clássico não é falta de dado: é construir a terceira versão do mesmo número. **Antes de escrever SQL novo, procure a view que já responde. Antes de criar métrica nova, veja se ela já está na série diária.**

## Regras de consulta

- Query em data warehouse (BigQuery, Snowflake, Redshift etc.) **costuma custar por byte lido ou por tempo de computação**: filtre a partição de data e use `LIMIT` na exploração. `SELECT *` numa tabela de eventos é a forma mais rápida de gastar sem aprender.
- Autentique com a **sua** conta. Credencial de serviço encontrada no acervo é segredo exposto: não leia, não copie, não use.
- Containers e exports de terceiros que estejam no acervo por precaução **não** são a configuração própria — confira antes de citar.

## Atribuição — três verdades que evitam discussão inútil

1. **Divergência entre analytics e plataforma de anúncio é esperada**, não bug: janela, modelo, fuso e definição de sessão diferem. Reconcilie a **tendência**, não o valor absoluto.
2. **Atribuição descreve correlação de caminho, não causa.** Para causa, é experimento.
3. Canais de mensagem (WhatsApp, Telegram, Messenger, SMS, apps de comunidade) e e-mail aberto em app chegam como direto ou referral quebrado — toda leitura de canal precisa dizer isso, e UTM correta (`padrao-de-utm`) é a defesa.

## As quatro camadas

| Camada | Pergunta | Cuidado |
| --- | --- | --- |
| Descritiva | o que aconteceu? | série agregada, janela declarada |
| Diagnóstica | por que aconteceu? | segmentação; duas mudanças na mesma janela não se separam pelo dado |
| Preditiva | o que tende a acontecer? | em faixa, com o que não sustenta — [`references/analise-preditiva.md`](references/analise-preditiva.md) |
| Prescritiva | o que fazer? | é decisão, não dado — [`pensamento-critico`](../pensamento-critico/SKILL.md) |

## Escolher a métrica certa

- **Métrica sem dono e sem decisão associada não entra no relatório.** Se ninguém muda de comportamento com o número, é ornamento.
- **Métrica que vira meta:** quando a métrica vira alvo, deixa de medir: impressão, número de posts e palavras publicadas viram alvo e param de medir qualidade.
- **Toda comparação declara janela e base.** "Subiu 40%" sem base é propaganda.
- **Diga a incerteza.** Amostra pequena, mês parcial e sazonalidade se declaram.

## Formato do relatório

```markdown
**Pergunta:** <a decisão que este dado serve>
**Resposta curta:** <uma frase com o número>

| Métrica | Valor | Janela | Fonte | Comparação |

**Como foi medido** — view/query, filtros, o que ficou de fora
**O que o dado não diz** — obrigatório
**Recomendação** — e o que a mudaria
```

Número em tabela ou linha própria, nunca só em prosa. Não declare "confirmado" sem ter rodado a query ou aberto o relatório nesta sessão.

## Referências

| Se a pergunta é… | Abra |
| --- | --- |
| previsão, projeção, tendência, "é crescimento ou ruído" | [`references/analise-preditiva.md`](references/analise-preditiva.md) |
| o projeto de dados real: warehouse, views, documentação, credenciais a evitar, instalação de tags; como preencher | [`references/contexto-do-projeto.md`](references/contexto-do-projeto.md) |
| mudanças recentes de plataforma que alteram leitura de medição (Google tag × GTM, beacon do Safari, orçamento entre canais do GA4) | [`references/mudancas-de-plataforma.md`](references/mudancas-de-plataforma.md) |

## Pesquisa externa e percurso de decisão

Associe cada indicador à decisão apoiada. Separe dado interno, pesquisa externa e hipótese; preserve período, geografia, população, denominador, método e limite. Alcance publicitário, membros e usuários ativos não são comparáveis diretamente. Analise também passagens entre aquisição, compra, ativação e entrega quando houver dados; evento técnico não prova receita ou recebimento.

## Conecta com

| Quando o trabalho for… | Vá para |
| --- | --- |
| Search Console, impressões, keyword, GEO | [`seo-e-geo`](../seo-e-geo/SKILL.md) |
| Qualidade, dono e catálogo do dado; privacidade | [`governanca-e-privacidade`](../governanca-e-privacidade/SKILL.md) |
| Desenhar o funil que o dado mede | [`operacoes-marketing`](../operacoes-marketing/SKILL.md) |
| Segmentar a base, coorte | [`crm-lifecycle`](../crm-lifecycle/SKILL.md) |
| Exigir o dado antes de aceitar um diagnóstico | [`exigencia-de-evidencia`](../exigencia-de-evidencia/SKILL.md) |
| Gerar, padronizar ou validar UTM; por que a sessão caiu em Unassigned | [`padrao-de-utm`](../padrao-de-utm/SKILL.md) |
| Automatizar coleta e envio | [`automacoes-integracoes`](../automacoes-integracoes/SKILL.md) |
| Dado em peça visual | [`infograficos`](../infograficos/SKILL.md) |
| Estruturar a decisão | [`pensamento-critico`](../pensamento-critico/SKILL.md) |

## Guard-rails

Consultar, ler view e montar relatório: livre. Criar/alterar view, tabela ou scheduled query, mexer em tag ou analytics de produção, exportar dado para fora: pergunte antes. Não envie dado com identificador pessoal para ferramenta externa.
