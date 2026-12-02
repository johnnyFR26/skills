# Guide the Eye

Steer attention to the zone where the story actually lives.

A dataset has many stories that live inside it. Sometimes it helps to add direction to a chart so your point lands faster and easier. Here are a few more data storytelling techniques you can apply to your charts to help drive your point home.

---

## 1. Split the Line at the Event

Anchor the chart around an event. Drop in a vertical dashed line at the moment it happened, then color the segment after it differently. This forces the audience to think in terms of "before vs. after" instead of reading the trend as one continuous story.

**Quando usar**: Algo claramente dividiu a timeline — lançamento de produto, mudança de política, transição de liderança, choque de mercado.

**Cuidado**: Se a ligação entre o evento e a mudança ainda é debatível, pule a recoloração e use uma anotação rotulada. Colorir a linha pode implicar causalidade.

---

## 2. Spotlight the Outlier

Pull one point out of the crowd. Give it color and a label, then drop the rest of the scatter to a quiet gray. This tells the audience which observation to focus on instead of leaving them to scan the cloud and guess.

**Quando usar**: A exceção é a história. Na maioria dos casos o padrão geral importa mais, mas quando o outlier é o ponto, destaque-o.

**Regra**: Sempre pareie a cor com um label. Um ponto vermelho sozinho ainda faz a audiência adivinhar o que estão olhando.

---

## 3. Highlight Around the Anchor

Most charts plot raw values and leave the audience to eyeball the gap to the benchmark. If the benchmark is the real story, flip the chart around it instead of treating it as a reference line.

Coloring the gap to the benchmark takes the insight out of the audience's head and puts it on the page, so the deviation is the first thing they see and the room aligns around it without anyone having to argue for it.

**Técnicas**:
- Barras coloridas mostrando acima/abaixo do plan
- Linha de referência como baseline, gaps coloridos
- Bullet chart com zona de benchmark

**Quando usar**: Quando "quanto desviou do target" é mais importante que "qual é o valor absoluto."

---

## 4. Show the Leader, Not the Race

Sometimes the story is about who was in front. A rank chart answers that directly, but it strips out the actual values and hides how close or far apart the series were.

A good compromise is to keep the line chart and highlight whoever is ahead at each point in time. Mute the rest to gray, and color only the segment where each series held the lead. The audience can still see the underlying values, and the time period each leader owned reads at a glance.

**Quando usar**: Competição entre categorias ao longo do tempo onde a liderança muda de mãos.

---

## 5. Show the Difference Instead of the Numbers

The right view depends on what the audience actually needs to take away:

- **Se os números crus contam a história** → grouped bar chart (ano passado vs. este ano)
- **Se só a comparação importa** → variance bars (gap a partir de zero, cor indica direção)
- **Se ambos importam mas a atenção deve ir para a mudança** → dumbbell chart (ambos os valores visíveis, linha conectando-os é o foco)

**Regra**: Não faça a audiência subtrair de cabeça. Se a diferença é o ponto, mostre a diferença.

---

## 6. Show the Distribution, Not Just the Mean

A bar chart of group means looks clean, but it hides the shape of the data underneath. Two groups can land on the same average and still tell completely different stories.

**Escolha a view que combina com a pergunta**:
- **Beeswarm** → cada observação plotada; certo quando outliers guiam a conversa
- **Box plot** → mediana + quartis; quando o meio da distribuição é o que importa
- **Histogram** → formato direto; quando a forma em si é a história

**Regra**: Se a pergunta é sobre variabilidade, spread, ou forma — a média sozinha não basta.

---

## 7. Show the Flow

Two bar charts side by side don't show how one thing turns into another. They are just two summaries that share a label. When the story is about movement between states, the connection itself needs to be the chart.

**Sankey diagram**: Categorias de origem à esquerda, destinos à direita, fitas entre elas proporcionais ao volume. Budget → spend, users → churned vs. retained, traffic → conversions.

**Quando usar**: Sempre que a pergunta for "para onde foi?" — orçamento para gastos, usuários para estados, tráfego para conversões.

---

## Resumo — Técnica por Situação

| Situação                                     | Técnica                                |
|----------------------------------------------|----------------------------------------|
| Evento dividiu a timeline                    | Split the Line at the Event            |
| A exceção é a história                       | Spotlight the Outlier                  |
| Desvio do benchmark é o ponto                | Highlight Around the Anchor            |
| Quem liderou importa mais que os valores     | Show the Leader, Not the Race          |
| A diferença é mais importante que os números | Show the Difference Instead            |
| A média esconde a verdade                    | Show the Distribution, Not the Mean    |
| O movimento entre estados é a história       | Show the Flow (Sankey)                 |
