---
name: relatorio-metricas
description: >
  Monta um relatório visual de métricas do Instagram (com gráficos) a partir de print,
  export do mLabs ou números digitados. Cobre desempenho geral de conteúdo (alcance,
  engajamento, seguidores) ou de uma campanha/iniciativa específica. Gera HTML na
  identidade visual da marca, renderizado em PNG/PDF pronto pra enviar ao cliente.
  Use quando o usuário pedir "relatório de métricas", "relatório pro cliente",
  "resultado do mês", "desempenho da campanha", ou mandar print/dados do Instagram/mLabs.
---

# /relatorio-metricas — Relatório Visual de Métricas

## Dependências

- **Identidade visual:** `marca/design-guide.md`
- **Contexto do negócio:** `_contexto/empresa.md`
- **Tom de voz:** `_contexto/preferencias.md`
- **Briefing do cliente (se aplicável):** `clientes/[nome-do-cliente]/briefing.md`
- **Princípios de gráficos:** seguir a skill `dataviz` (paleta, formas de gráfico, tema claro/escuro) ao montar os gráficos
- **Renderização:** Playwright CLI (`npx playwright screenshot`)

---

## Workflow

### Passo 1 — Entender o pedido

Perguntar, se não estiver claro:
1. **Pra quem é:** Juliana (marca pessoal), um cliente específico, ou a igreja
2. **Tipo:** desempenho geral do período (alcance, engajamento, crescimento de seguidores) ou de uma campanha/iniciativa específica (lançamento, ação pontual)
3. **Período:** de quando até quando

### Passo 2 — Coletar os dados

O usuário pode fornecer os dados de três formas:
- **Print de tela** (Instagram Insights ou mLabs): ler a imagem e extrair os números visíveis
- **Export/texto colado do mLabs**: ler os dados fornecidos
- **Números digitados direto na conversa**

Se faltar algum dado importante pra contar a história (ex: não tem comparação com período anterior), perguntar se o usuário tem ou se segue só com o período atual.

Nunca inventar números que não foram fornecidos. Se um dado não estiver disponível, omitir a métrica ou marcar como "sem dado comparativo".

### Passo 3 — Analisar

Identificar:
- **Destaques positivos:** métricas em crescimento, conteúdos que performaram acima da média
- **Pontos de atenção:** quedas ou métricas abaixo do esperado (mencionar com contexto, não só o número cru)
- **Comparação com o período anterior**, se houver dado
- **1-2 recomendações práticas** pro próximo período, calibradas pelo `briefing.md` do cliente quando existir

### Passo 4 — Montar o relatório visual

Ler `marca/design-guide.md` pra cores, tipografia e logo. Seguir os princípios de gráfico da skill `dataviz`: escolher a forma certa pro dado (barra pra comparação entre categorias, linha pra evolução no tempo, não usar pizza pra mais de 3-4 fatias), aplicar a paleta consistente em modo claro e escuro.

Estrutura sugerida do HTML:
1. **Capa:** nome do cliente/marca, período, logo
2. **Resumo executivo:** 2-3 frases com o panorama geral
3. **Gráfico(s) principal(is):** evolução das métricas-chave no período
4. **Números-chave:** cards com os valores principais e variação (%) vs período anterior
5. **Destaques:** conteúdos/ações que performaram melhor
6. **Recomendações:** próximos passos

Renderizar via CLI:
```bash
npx playwright screenshot --viewport-size=1080,1350 --full-page "file:///caminho/absoluto/relatorio.html" "relatorio.png"
```

Se o usuário quiser PDF em vez de imagem, usar:
```bash
npx playwright pdf "file:///caminho/absoluto/relatorio.html" "relatorio.pdf"
```

### Passo 5 — Aprovação

Mostrar o relatório renderizado. Perguntar se quer ajustar algum número, gráfico ou destaque antes de considerar final.

### Passo 6 — Salvar

- Cliente: `clientes/[nome-do-cliente]/relatorios/relatorio-[periodo].html` + `.png`/`.pdf`
- Juliana (marca pessoal): `conteudo/relatorios/relatorio-[periodo].html` + `.png`/`.pdf`
- Igreja: `igreja/relatorios/relatorio-[periodo].html` + `.png`/`.pdf`

---

## Regras

- Nunca inventar ou estimar números que não foram fornecidos pelo usuário
- Se os dados vierem incompletos, avisar antes de montar o relatório
- Tom segue `_contexto/preferencias.md`: direto e estratégico, sem inflar resultado fraco com linguagem genérica
- Gráficos seguem os princípios da skill `dataviz` — nunca cores aleatórias ou gráfico de pizza pra muitas categorias
- Identidade visual sempre de `marca/design-guide.md`
