---
name: planejamento-conteudo
description: >
  Monta o calendário editorial semanal ou mensal — pilares, formatos, temas e CTAs —
  pra Juliana, pra um cliente de consultoria ou pra Igreja Batista Central. Use quando
  o usuário pedir "planejamento de conteúdo", "calendário editorial", "monta o
  planejamento do mês", "estratégia de posicionamento pra [cliente/igreja]".
---

# /planejamento-conteudo — Calendário Editorial

## Dependências

- **Contexto do negócio:** `_contexto/empresa.md`
- **Tom de voz:** `_contexto/preferencias.md`
- **Se for cliente:** `clientes/[nome-do-cliente]/briefing.md`

---

## Workflow

### Passo 1 — Pra quem é o planejamento

Perguntar, se não estiver claro:
1. **Pra quem:** Juliana (marca pessoal), um cliente específico, ou Igreja Batista Central
2. **Período:** semana ou mês, e a partir de quando

### Passo 2 — Puxar o posicionamento

- **Se for cliente:** ler `clientes/[nome-do-cliente]/briefing.md`. Se o arquivo não existir ou estiver incompleto, perguntar posicionamento, nicho, avatar e pilares de conteúdo antes de seguir.
- **Se for Juliana:** usar o posicionamento descrito em `_contexto/empresa.md` (feminilidade em Deus, fé, identidade, rotina, disciplina, lifestyle) e o foco atual em `_contexto/estrategia.md` (mentoria).
- **Se for a igreja:** perguntar se há algum evento, campanha ou data específica no período (ex: Vox Conference, Central Music, datas do calendário litúrgico).

### Passo 3 — Confirmar os pilares

Confirmar ou definir com o usuário 2 a 4 pilares de conteúdo do período (temas centrais que vão se repetir). Não inventar pilares novos se já existirem definidos no briefing do cliente ou no contexto da Juliana — só confirmar.

### Passo 4 — Objetivo do período

Perguntar se há um objetivo específico (lançamento, campanha, evento, aumento de engajamento, autoridade, venda). Isso muda a proporção entre conteúdo institucional, de conversão e de relacionamento — mais conversão perto de um lançamento, mais relacionamento em período neutro.

### Passo 5 — Montar o calendário

Gerar uma tabela markdown distribuída ao longo do período pedido, com as colunas:

| Data | Pilar | Formato | Tema/Gancho | CTA |
|---|---|---|---|---|

- **Formato:** Reels, carrossel, Story, feed estático — variar, não repetir o mesmo formato em sequência
- **Tema/Gancho:** específico ao pilar e ao momento, nunca genérico (nada de "você já parou pra pensar..." ou fórmulas prontas de criador de conteúdo)
- **CTA:** varia por peça (comentar, salvar, compartilhar, clicar no link, mandar DM) — não repetir o mesmo CTA toda hora
- Evitar redundância entre pilares na mesma semana

### Passo 6 — Aprovação

Apresentar o calendário pro usuário antes de salvar. Perguntar se quer ajustar algum dia, pilar ou tema.

### Passo 7 — Salvar

Depois de aprovado, salvar em markdown:
- Juliana: `conteudo/planejamento-[periodo].md`
- Cliente: `clientes/[nome-do-cliente]/planejamento-[periodo].md`
- Igreja: `igreja/planejamento-[periodo].md`

---

## Regras

- Tom segue `_contexto/preferencias.md`: direto, natural, estratégico, próximo — sem "cara de IA"
- Pra conteúdo da igreja: linguagem inspiradora, forte, fundamentada na fé — diferente do tom mais estratégico/comercial usado com clientes e marca pessoal
- Ganchos específicos, nunca fórmulas genéricas de criador de conteúdo
- Não repetir formato ou CTA em peças consecutivas
- Não inventar pilares, eventos ou dados que não foram confirmados pelo usuário ou não estão no briefing
