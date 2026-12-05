# Interface — dados-e-metricas

**Quando entra:** Dados, métricas e performance: consultar o que já existe (views, queries, painéis) antes de construir de novo, GA4 e GTM, atribuição e por que os números não batem, as quatro camadas de análise, métrica que não vira vaidade, relatório com janela, base e incerteza. Use para "quantos", "qual o número", "KPI", "dashboard", "BigQuery", "GA4", "GTM", "conversão", "atribuição", "de onde vem o tráfego", "os números não batem", "cohort", "SQL", "análise preditiva". NÃO use para Search Console e keyword (`seo-e-geo`), processo do funil (`operacoes-marketing`) nem governança do dado (`governanca-e-privacidade`).

**Recebe:** pergunta de decisão, dados, período e definição dos indicadores

**Entrega:** análise rastreável com limites e implicação para a decisão

**Fronteira:** Aplica o método transferível. Contexto específico vem das referências; uma peça de canal usa a skill de produção do canal, quando houver. Não reabre decisões nem amplia a autorização.

## Componentes de contexto

Os caminhos abaixo são relativos à pasta desta skill (as skills da suíte ficam lado a lado na pasta de skills); se a skill citada não estiver instalada, siga sem ela. Abra somente o componente necessário ao pedido. A instrução atual do usuário e as permissões do ambiente prevalecem sobre estes contratos.

- **Contrato comum** — `../roteador-de-skills/references/interfaces/contrato.md`. Para preservar objetivo, autorização, fontes e passagem de trabalho.
- **Interlocutor** — `../roteador-de-skills/references/interfaces/interlocutor.md`. Ao conversar com o usuário ou distinguir interlocutor de autor da peça.
- **Negócio** — `../roteador-de-skills/references/interfaces/negocio.md`. Quando produto, público, promessa, números ou decisão da empresa importarem.
- **Ambiente e ferramentas** — `../roteador-de-skills/references/interfaces/ambiente.md`. Antes de escolher conector, CLI, configuração ou agendador.
- **Formatos e documentos** — `../roteador-de-skills/references/interfaces/formatos.md`. Ao escolher o artefato, o canal e o executor de documento ou peça.
- **Evidência de mercado e decisão** — `../roteador-de-skills/references/interfaces/mercado.md`. Quando conteúdo, planejamento, análise ou sistema depender de mercado, comportamento, oferta ou delegação de tarefas; dispensar pesquisa em tarefa simples.

## Relações

- **Se for preciso avaliar inferência ou causalidade → pensamento-critico** (`propria:pensamento-critico`). Entregue: análise rastreável com limites e implicação para a decisão; decisões, fontes, restrições e pendências preservadas. Localização: `../pensamento-critico/SKILL.md`.
- **Se uma afirmação importante ainda não estiver sustentada → exigencia-de-evidencia** (`propria:exigencia-de-evidencia`). Entregue: análise rastreável com limites e implicação para a decisão; decisões, fontes, restrições e pendências preservadas. Localização: `../exigencia-de-evidencia/SKILL.md`.

## Passagem e verificação

Passe objetivo, fatos com fonte, decisões já tomadas, artefatos, restrições e pendências. Reutilize o briefing; pergunte somente o que ainda muda materialmente a execução. Encaminhamento não é autorização para delegar a outro agente, publicar, enviar, gastar ou alterar outro sistema.

Conferir origem, período, agregação, qualidade e reprodução; correlação ou atribuição observacional não provam causalidade.

A skill seguinte preserva a distinção entre fato, hipótese, exemplo e proposta. Memória pessoal, voz assinada e fatos do negócio permanecem nas respectivas fontes.
