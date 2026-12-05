# dados-e-metricas

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Dados e operação**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Dados, métricas e performance: consultar o que já existe (views, queries, painéis) antes de construir de novo, GA4 e GTM, atribuição e por que os números não batem, as quatro camadas de análise, métrica que não vira vaidade, relatório com janela, base e incerteza.

**Quando usar.** Use para "quantos", "qual o número", "KPI", "dashboard", "BigQuery", "GA4", "GTM", "conversão", "atribuição", "de onde vem o tráfego", "os números não batem", "cohort", "SQL", "análise preditiva".

**Quando não usar.** NÃO use para Search Console e keyword (`seo-e-geo`), processo do funil (`operacoes-marketing`) nem governança do dado (`governanca-e-privacidade`).

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Abra o agente na raiz do projeto (onde está o CONTEXTO-DO-PROJETO.md) e informe a ferramenta de analytics e o período.
2. Peça a pergunta de negócio, não a métrica: a skill primeiro procura view, query ou painel existente.
3. Confira a definição de cada número e a janela de atribuição antes de comparar fontes.

## Exemplo

**Pedido ao agente:**

> Uma clínica odontológica em Lisboa vê 320 marcações no CRM e 210 conversões no GA4 no mesmo mês. Por que os números não batem?

**O que você recebe:**

Diagnóstico por camada (coleta, processamento, definição, apresentação). Tabela com as causas prováveis: marcações por telefone sem evento, consentimento recusado, janela de atribuição diferente. Quais comparações fazer primeiro, o que checar no GTM e uma definição única de 'marcação' para os dois lados.

## O que vem no repositório

```
SKILL.md
references/
  analise-preditiva.md
  contexto-do-projeto.md
  interface.md
  mudancas-de-plataforma.md
```

## Configuração

## Contexto do projeto

A skill se adapta ao seu negócio, mercado e país pelo arquivo `CONTEXTO-DO-PROJETO.md` na raiz do projeto
(ou o caminho em `CONTEXTO_PROJETO`). O modelo completo vem neste repositório
(`CONTEXTO-DO-PROJETO.modelo.md`); a skill lê só os campos abaixo. Se faltar algum, o agente pergunta só o que
a tarefa precisa e oferece gravar — nunca inventa.

| Campo | O que é / exemplo |
| --- | --- |
| `dados.analytics` | ex.: GA4, Matomo, Plausible |
| `dados.tag_manager` | ex.: Google Tag Manager, server-side |
| `dados.metricas_norte` | 1 a 3 métricas que decidem |
| `dados.padrao_utm` | link para o registro de campanhas, se houver |
| `dados.warehouse` | ver `references/contexto-do-projeto.md` da skill |
| `dados.views_e_documentacao` | ver `references/contexto-do-projeto.md` da skill |
| `dados.conversao_instrumentada` | ver `references/contexto-do-projeto.md` da skill |
| `mercado.jurisdicao_privacidade` | ex.: LGPD, GDPR, CCPA/CPRA, nenhuma específica |
| `mercado.fuso` | ex.: America/Sao_Paulo, Europe/Lisbon |
| `mercado.moeda` | ex.: BRL, EUR, MXN, USD |
| `canais.ativos` | site, blog, e-mail, Instagram, LinkedIn, YouTube, WhatsApp, comunidade, mídia paga… |
| `operacao.regras_do_projeto` | arquivo de regras/guardrails do projeto, se houver |

Detalhes, exemplos e o que acontece sem cada campo: `references/contexto-do-projeto.md` dentro da skill.

### Variáveis de ambiente

Esta skill **não lê variável de ambiente**.

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-dados-e-metricas
cd skill-dados-e-metricas
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Com `--projeto`, o instalador também cria no projeto o `CONTEXTO-DO-PROJETO.md` (a partir do modelo) e o
`marca.json` (a partir do exemplo), **só se ainda não existirem**. Preencha os dois com os dados do seu negócio.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `dados-e-metricas` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`automacoes-integracoes`](https://github.com/clubmartech/skill-automacoes-integracoes)
- [`crm-lifecycle`](https://github.com/clubmartech/skill-crm-lifecycle)
- [`exigencia-de-evidencia`](https://github.com/clubmartech/skill-exigencia-de-evidencia)
- [`governanca-e-privacidade`](https://github.com/clubmartech/skill-governanca-e-privacidade)
- [`infograficos`](https://github.com/clubmartech/skill-infograficos)
- [`operacoes-marketing`](https://github.com/clubmartech/skill-operacoes-marketing)
- [`padrao-de-utm`](https://github.com/clubmartech/skill-padrao-de-utm)
- [`pensamento-critico`](https://github.com/clubmartech/skill-pensamento-critico)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)
- [`seo-e-geo`](https://github.com/clubmartech/skill-seo-e-geo)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
