# Avoid Credibility Killers

Credibility-killers that quietly sabotage your data story.

Small mistakes in charts destroy credibility fast. As an analyst, your audience trusts you to present data honestly and clearly. When something looks wrong, they question everything else you've shown them. Here are the most common chart mistakes that kill credibility and how to avoid them.

---

## 1. Cognitive Overload

Avoid bright colors, gradients, and 3D effects. They distract from your data and make charts harder to read. Stick to simple, clean designs that highlight your message.

**Fix**: Use 2–3 colors maximum, avoid gradients, skip 3D charts entirely.

**Princípio**: Reduza a complexidade visual. Cada elemento extra que não carrega informação é ruído.

---

## 2. Truncated Axis

Starting your axis at a non-zero value exaggerates small differences and looks manipulative. Even if your data is correct, the visual impression misleads viewers.

**Fix**: Always start bar charts at zero. For line charts, you can truncate if you clearly label the break.

**Regra prática**:
- Bar chart → eixo SEMPRE começa em zero
- Line chart → pode truncar SE rotular claramente o corte
- Nunca truncar para exagerar uma diferença pequena

---

## 3. Cherry Picking

Showing only favorable data ranges, dropping inconvenient categories, or trimming time periods to support your narrative destroys trust.

**Fix**: Show complete data ranges. If you must filter, clearly explain why and acknowledge what's excluded.

**Regra**: Transparência sobre o que foi filtrado é obrigatória. "Mostramos 2020–2024 porque..." é aceitável. Omitir silenciosamente não é.

---

## 4. Bad Binning on Histograms

Wrong bin sizes in histograms hide patterns or create noise. Wrong bin counts hide the real patterns in your data.

**Fix**: Start with square root of sample size for bin count, then adjust based on what reveals true patterns.

**Fórmula de partida**: `bins = √n` (raiz quadrada do tamanho da amostra).

Depois ajuste:
- Poucos bins → esconde padrões bimodais
- Muitos bins → cria ruído visual
- O objetivo é revelar a forma real dos dados

---

## 5. Underlabeling

If your audience can't quickly understand what a chart is showing, clear labels, units, a source, and a legend are essential. Without them, the chart becomes a guessing game, making it harder to interpret and easier to misunderstand.

**Fix**: If the chart isn't immediately clear, it needs to explain what it shows, where the data comes from, and how to read it.

**Checklist mínimo de labels**:
- [ ] Título claro
- [ ] Unidades nos eixos (%, $, K, M)
- [ ] Fonte dos dados
- [ ] Legenda (ou labels diretos)
- [ ] Período temporal

---

## 6. Dual Axis

Using two vertical axes in one chart can make separate lines look more related than they really are. Each axis uses its own scale, so viewers might think the series share the same base and unit.

**Fix**: If you need to compare two metrics, consider small multiples or a common index instead. Dual axes can mislead viewers about relationships.

**Alternativas**:
- Small multiples — cada métrica em seu painel
- Índice comum — normalize ambas as séries para uma base comum (ex: 100 = janeiro)
- Dois gráficos empilhados — compartilham o eixo X, cada um com seu Y

---

## 7. Smoothing Lines

Smoothing makes a line chart look clean but it wipes out the spikes and dips that matter. Keep the raw line.

**Fix**: For trends, use a best-fit line or LOESS in scatter plots instead of smoothed time series.

**Regra**: A linha crua é a verdade. Suavização é interpretação — se usar, sempre mostre a linha original também.

---

## Resumo Rápido

| # | Erro                    | Risco                              | Fix                                           |
|---|-------------------------|------------------------------------|------------------------------------------------|
| 1 | Cognitive Overload      | Distração, dificuldade de leitura  | 2–3 cores, sem 3D, sem gradientes             |
| 2 | Truncated Axis          | Exagero de diferenças              | Zero baseline para bars; label o corte em lines|
| 3 | Cherry Picking          | Perda de confiança                 | Range completo + justificativa de filtros      |
| 4 | Bad Binning             | Padrões escondidos ou ruído        | √n como ponto de partida                      |
| 5 | Underlabeling           | Chart vira adivinhação             | Título, unidades, fonte, legenda, período      |
| 6 | Dual Axis               | Correlação falsa implícita         | Small multiples ou índice comum                |
| 7 | Smoothing Lines         | Esconde spikes e dips reais        | Linha crua; best-fit só em scatter             |
