---
name: data-visualization
description: "Skill completa de Data Visualization e Data Storytelling. Use SEMPRE que o usuário mencionar: gráficos, charts, dashboards, visualização de dados, data storytelling, apresentação de dados, slide de dados, escolher tipo de gráfico, bar chart, line chart, scatter plot, pie chart, treemap, histograma, box plot, tabelas de dados, small multiples, anotações em gráficos, paleta de cores para dados, credibilidade de gráficos, storyboard de dados, estrutura de slides, apresentação para stakeholders, checklist de gráficos, comunicação de insights, linguagem de autoridade, so what do slide, framing de apresentação, resume de analista, ou qualquer tarefa que envolva transformar dados em visualizações claras e impactantes."
argument-hint: "Descreva o que precisa: que tipo de dado quer visualizar, para qual audiência, ou qual insight comunicar"
---

# Data Visualization & Storytelling

Skill completa para criar visualizações de dados claras, honestas e impactantes. Cobre desde a escolha do tipo certo de gráfico até a construção de narrativas visuais para diferentes audiências.

> **OBRIGATÓRIO**: Toda decisão de visualização DEVE ser justificada pelo tipo de dado, pela audiência e pelo insight a comunicar. Nunca escolha um gráfico por estética — escolha pela clareza da mensagem.

---

## Quando Usar

- Escolher o tipo certo de gráfico para um dataset
- Criar ou revisar dashboards e visualizações
- Montar apresentações com dados para stakeholders
- Evitar erros comuns que destroem credibilidade
- Destacar insights e guiar a atenção do leitor
- Adaptar visualizações para diferentes audiências (técnica vs. negócio)
- Usar tabelas quando são mais eficazes que gráficos
- Aplicar técnicas de small multiples para dados complexos
- Planejar narrativas visuais (data storyboarding)
- Escolher paletas de cores acessíveis e com significado
- Estruturar slides para apresentações de dados
- Comunicar desafios técnicos para audiências mistas
- Enquadrar o problema antes de mostrar dados (framing)
- Garantir que cada slide tem um propósito claro (the 'So What')
- Falar sobre dados com autoridade e clareza (linguagem)

---

## Procedimento Principal

### 1. Entender o Contexto

Antes de criar qualquer visualização, responda:

1. **Qual insight quero comunicar?** (a mensagem principal, em uma frase)
2. **Quem é minha audiência?** (técnica, negócio, mista — ver [Creating for Context](./references/creating-for-context.md))
3. **Qual é o tipo de dado?** (categórico, temporal, distribuição, parte-todo, relação, geográfico)
4. **Quanto tempo a audiência tem?** (7 segundos de skim vs. análise profunda)
5. **Qual ação espero da audiência?** (decisão, alinhamento, exploração)

### 2. Escolher o Tipo de Gráfico

Consulte [Pick the Right Chart](./references/chart-selection.md) e siga esta lógica:

| Objetivo                     | Gráfico Recomendado                        |
|------------------------------|---------------------------------------------|
| Comparar categorias          | Bar Chart, Column Chart, Stacked Bar        |
| Mostrar tendências no tempo  | Line Chart, Area Chart, Slope Chart         |
| Entender distribuição        | Histogram, Box Plot                         |
| Partes de um todo            | Pie/Donut (≤5 categorias), Treemap         |
| Explorar relações            | Scatter Plot, Bubble Chart                  |
| Dados geográficos            | Choropleth Map                              |
| Valores exatos e lookup      | Tabela (ver [A Case for Tables](./references/tables.md)) |

**Regra**: se a audiência precisa de valores exatos, considere uma tabela antes de um gráfico.

### 3. Evitar Erros de Credibilidade

Consulte [Avoid Credibility Killers](./references/credibility-killers.md). Erros que destroem confiança:

| Erro                        | Fix                                                      |
|-----------------------------|----------------------------------------------------------|
| Sobrecarga cognitiva        | Máximo 2–3 cores, sem 3D, sem gradientes                |
| Eixo truncado               | Sempre começar bar charts em zero                        |
| Cherry picking              | Mostrar o range completo dos dados                       |
| Bins errados em histograma  | Começar com √n bins e ajustar                            |
| Falta de labels             | Fonte, unidades, título e legenda sempre presentes       |
| Eixo duplo                  | Preferir small multiples ou índice comum                 |
| Suavização excessiva        | Manter linha crua; usar best-fit apenas em scatter       |

### 4. Destacar o Insight

Consulte [Make the Data Pop](./references/make-data-pop.md) e [Guide the Eye](./references/guide-the-eye.md):

- **Labels diretos** em vez de legenda (reduz carga cognitiva)
- **Destaque com contraste** — uma cor forte para o ponto principal, cinza para o resto
- **Callouts e anotações** — nome o evento, explique o spike
- **Âncoras visuais** — linhas de referência, regiões sombreadas, targets
- **Contexto para enquadrar** — baseline, comparação, banda de referência

Técnicas avançadas do [Guide the Eye](./references/guide-the-eye.md):
- Dividir a linha no evento (antes vs. depois)
- Spotlight no outlier
- Destacar desvios em relação ao benchmark
- Mostrar o líder, não a corrida
- Mostrar a diferença, não os números
- Mostrar a distribuição, não só a média
- Mostrar o fluxo (Sankey)

### 5. Simplificar com Small Multiples

Quando um gráfico faz demais, divida em painéis. Consulte [Small Multiples](./references/small-multiples.md):

- **Mesmo gráfico, muitas vezes** — uma série focal por painel, resto em cinza
- **Uma história por painel** — headline próprio em cada painel
- **Narrativa em sequência** — painéis que constroem o argumento passo a passo
- **Declutter de reações** — um evento, múltiplas métricas, cada uma em seu painel

**Quando usar**: várias categorias competindo no mesmo eixo, períodos de tempo empilhados, ou uma história que precisa se desenrolar em etapas.

**Quando NÃO usar**: uma tendência clara, um ranking limpo, ou uma decisão única — um só gráfico basta.

### 6. Adaptar para a Audiência

Consulte [Creating for Context](./references/creating-for-context.md) e [Navigating Technical Challenges](./references/technical-challenges.md):

**Audiência científica**: eixos rotulados, escalas consistentes, barras de erro, layout convencional. O leitor questiona — projete para escrutínio.

**Audiência de negócio**: takeaway no título, destaque no trend principal, remova elementos que não suportam a mensagem. Rapidez > completude.

**Audiência mista**: construa contexto em camadas — comece com o outcome que todos valorizam, depois adicione a análise por trás.

**Três forças que moldam todo gráfico**:
- **Audiência** — quem são e o que esperam
- **Detalhe** — quanto mostrar antes de perder atenção
- **Tom** — o mood combina com a seriedade do tema?

### 7. Enquadrar o Problema Antes de Tudo

Consulte [Why Most Slides Fail Before Slide 2](./references/slides-fail-before-slide-2.md):

Você tem 30 segundos — talvez menos — para provar que seu ponto importa. A maioria dos analistas faz data dump sem alinhar a sala primeiro. Sem framing, cada pessoa sai com uma conclusão diferente.

**Antes de mostrar qualquer dado, responda**:
1. O que exatamente estamos aqui para resolver?
2. O que está e o que não está em escopo?
3. O que as pessoas devem prestar atenção?

### 8. Garantir que Todo Slide Tem Trabalho

Consulte [Crafting the 'So What'](./references/crafting-the-so-what.md):

Cada slide precisa justificar sua existência. Os 7 propósitos de slide:

| Propósito    | Job do Slide                                           |
|--------------|--------------------------------------------------------|
| **Point**    | Declarar a ideia mais importante                       |
| **Proof**    | Mostrar a evidência que sustenta a conclusão           |
| **Risk**     | Alertar sobre o que pode dar errado                    |
| **Decision** | Definir opções e provocar uma escolha                  |
| **Context**  | Dar o mínimo de história para o insight funcionar      |
| **Progress** | Mostrar onde estamos e o que falta                     |
| **Impact**   | Mostrar o que mudou após uma ação                      |

**Regra**: Se a audiência não consegue identificar o job do slide em segundos, refaça.

### 9. Falar com Autoridade Sobre os Dados

Consulte [The Language of Authority](./references/language-of-authority.md):

Linguagem é parte da análise, não decoração. 5 regras:

1. **Hard part first** — Comece pelo problema, termine com controle
2. **Corte linguagem soft** — Sem "maybe", "kind of", "sort of" excessivos
3. **Frases curtas para impacto** — Ritmo lê como controle
4. **Sem hype** — "jumped from X to Y" em vez de "exploded"
5. **Insight na frente** — Headline primeiro, evidência depois

### 10. Estruturar a Apresentação

Consulte [Slide Structures](./references/slide-structures.md) e [Cognitive Slide Structures](./references/cognitive-slide-structures.md):

**Layouts de slide**:
- Chart Center — insight único e poderoso
- Chart Left + Text Right — análise que precisa de contexto
- Chart Left + Annotations — walkthrough sequencial
- Dual Chart Comparison — antes/depois, A/B
- Annotated Center — um chart central com múltiplos callouts

**Estruturas cognitivas** (match the message to the moment):
1. Problem → Question → Goal
2. Situation → Complication → Resolution
3. Recap → What's New → Today's Focus
4. Hypothesis → Test → Hold the Result
5. Objective → Options → Hold Trade-offs
6. What → So What → Hold "Now What"
7. Vision → Evidence → Hold Priorities

### 11. Planejar a Narrativa (Storyboarding)

Consulte [Data Storyboarding Worksheet](./references/storyboarding-worksheet.md) para planejar:

1. **Purpose & Audience** — pergunta, audiência, contexto, stakes
2. **Key Message** — se lembrarem uma coisa, que seja esta
3. **Data & Evidence** — datasets, caveats, hierarquia de insights
4. **Narrative Outline** — Hook → Conflict → Climax → Resolution (com chart type por beat)
5. **Design Plan** — labels, unidades, acessibilidade, cores, anotações
6. **Call to Action** — o que a audiência deve fazer com essa informação

### 12. Escolher Cores com Propósito

Consulte [Color Palettes](./references/color-palettes.md):

| Tipo de Paleta | Quando Usar                                      | Exemplo              |
|----------------|--------------------------------------------------|----------------------|
| Sequential     | Valores ordenados (rates, counts, intensidade)   | Viridis, Blues       |
| Diverging      | Desvio de referência (zero, target, média)       | RdBu, BrBG          |
| Qualitative    | Categorias sem ordem                             | Okabe-Ito, Tableau 10|

**Regras**:
- Comece com cinza — cinza é a baseline
- Decida o papel da cor: destacar, agrupar, ordenar ou contrastar
- Sempre verifique acessibilidade para daltonismo (CVD)
- Teste contraste com ferramentas como Coolors Contrast Checker

### 13. Validar com Checklist

Execute o [Chart Checklist](./references/chart-checklist.md) de 21 itens antes de finalizar qualquer visualização. Cobre:

- Fonte de dados citada
- Labels e unidades corretas
- Decimais consistentes
- Texto legível em todos os dispositivos
- Sem decoração desnecessária
- Título claro e impactante
- Eixos com escala honesta
- Dados ordenados com propósito
- Cores acessíveis e com significado
- Transparência (sem cherry-picking)
- Tipo de gráfico adequado ao dado
- Design adaptado à audiência
- Funciona fora de contexto

---

## Princípios Fundamentais (Inegociáveis)

| Princípio           | Regra                                                                 |
|----------------------|-----------------------------------------------------------------------|
| **Honestidade**      | Nunca distorça dados — eixos em zero, ranges completos, caveats claros |
| **Clareza**          | Se o leitor não entende em 7 segundos, simplifique                    |
| **Propósito**        | Cada elemento visual deve justificar sua presença                     |
| **Contexto**         | Um número sozinho não é insight — sempre forneça comparação           |
| **Acessibilidade**   | Paletas CVD-friendly, contraste WCAG AA, não dependa só de cor        |
| **Audiência-first**  | O design serve o leitor, não o analista                               |

---

## Anti-padrões a Evitar

| Anti-padrão                            | Problema                                   | Solução                                     |
|----------------------------------------|--------------------------------------------|----------------------------------------------|
| Gráfico 3D                             | Distorce proporções                        | Sempre 2D                                   |
| Pie chart com 8+ fatias                | Impossível comparar                        | Treemap ou bar chart                         |
| Eixo que não começa em zero            | Exagera diferenças                         | Zero baseline ou label claro do corte       |
| Legenda em vez de label direto         | Força scan back-and-forth                  | Label diretamente no dado                    |
| Todas as séries com mesma ênfase       | Nada se destaca                            | Cinza no contexto, cor no focal              |
| Suavização de linhas                   | Esconde spikes e dips reais                | Linha crua + best-fit se necessário          |
| Eixo duplo                             | Implica relação que pode não existir       | Small multiples ou índice comum              |
| Título descritivo genérico             | "Revenue by Quarter" não diz nada          | Título que comunica o insight                |
| Cores aleatórias                       | Sem significado, confusas                  | Paleta com propósito + cinza como base       |
| Dados sem fonte                        | Destrói credibilidade                      | Sempre citar fonte e período                 |
| Data dump sem framing                  | Sala desalinhada, cada um ouve algo diferente | Frame the problem no slide 1              |
| Slide sem propósito claro              | Audiência não sabe por que está olhando    | Todo slide tem um job: Point, Proof, Risk, Decision, Context, Progress, Impact |
| Linguagem hedging excessiva            | Transmite insegurança                      | Posicione-se, marque a fronteira do desconhecido |
| Hype e superlativos                    | Perde credibilidade                        | Mostre com números, não venda com adjetivos  |

---

## Referências

### Module 01 — The Data
- [Pick the Right Chart](./references/chart-selection.md)
- [Avoid Credibility Killers](./references/credibility-killers.md)
- [Make the Data Pop](./references/make-data-pop.md)
- [Creating for Context](./references/creating-for-context.md)
- [A Case for Tables](./references/tables.md)
- [Guide the Eye](./references/guide-the-eye.md)
- [Small Multiples](./references/small-multiples.md)

### Module 02 — The Presentation
- [Why Most Slides Fail Before Slide 2](./references/slides-fail-before-slide-2.md)
- [Crafting the 'So What'](./references/crafting-the-so-what.md)
- [Navigating Technical Challenges](./references/technical-challenges.md)
- [The Language of Authority](./references/language-of-authority.md)

### Resources
- [Slide Structures](./references/slide-structures.md)
- [7 Cognitive Slide Structures](./references/cognitive-slide-structures.md)
- [Data Storyboarding Worksheet](./references/storyboarding-worksheet.md)
- [Chart Checklist](./references/chart-checklist.md)
- [Color Palettes](./references/color-palettes.md)
- [Resume Checklist](./references/resume-checklist.md)
