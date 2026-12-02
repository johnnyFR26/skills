# Pick the Right Chart

Match your insight to the clearest visual form.

The right chart type makes your analysis clear and credible. The wrong one confuses your audience and undermines your findings. Use this guide to match your data and message to the most effective visual format.

---

## Comparing Categories

When you need to compare values across different groups, products, or regions, these charts make differences clear and rankings obvious. They excel at showing which categories perform best and help your audience quickly grasp relative performance.

### Bar Chart

Bar charts excel at showing rankings and comparisons. They work best when category names are lengthy as the horizontal layout gives you plenty of space for labels. Differences between values become immediately clear. Use them especially when you need to prioritize readability over visual impact and have categories that would be cramped in a vertical format.

**Best for**: Long category names, rankings, readability-first comparisons.

### Column Chart

Column charts create strong visual impact by emphasizing height differences between categories. They work best with short category names and a small number of categories so labels remain readable. Comparisons become quick and intuitive. Use them especially when you want to highlight both the ranking and the specific values of each category.

**Best for**: Short category names, small number of categories, visual impact.

### Stacked Bar / Column

Stacked charts tell a dual story. They show both the total value and the composition within each category. They work best with a few distinct subcategories where some segments are clearly larger than others. The breakdown becomes more meaningful when you need to answer both "how much in total" and "what's driving that total."

**Best for**: Total + composition, few subcategories, answering "what drives the total."

---

## Showing Trends Over Time

When your data has a time component and you need to show change, growth, or patterns, these charts reveal the story of how things evolve. Use them for performance tracking, forecasting, and identifying seasonal patterns that might be hidden in static snapshots.

### Line Chart

Line charts are the gold standard for time series data. They connect data points to reveal patterns, trends, and changes over time. They excel at showing continuous data with regular intervals. Growth, decline, or cyclical patterns become easy to spot. Use them especially when you need to emphasize the trajectory and rate of change rather than individual data points.

**Best for**: Continuous time series, trajectory, rate of change.

### Area / Stacked Area

Area charts show how different segments contribute to a total over time. They make it easy to spot which parts are growing, shrinking, or staying steady. Use them especially when you need to see both the overall trend and which components are driving the change.

**Best for**: Segment contributions over time, overall trend + component drivers.

### Slope Chart

Slope charts strip away everything except what matters most. They focus on direction and magnitude of change between two specific points in time. They're incredibly effective for before/after comparisons. Winners and losers become immediately obvious. Use them especially when you need to rank multiple items by their rate of change rather than their absolute performance.

**Best for**: Before/after comparisons, direction and magnitude of change, ranking by rate of change.

---

## Understanding Data Distribution

When you need to understand how your data is spread out, find outliers, or compare distributions, these charts reveal the hidden patterns in your numbers. They help you spot weird values and see where most of your data falls.

### Histogram

Histograms reveal the shape of your data by grouping values into bins. They show how frequently each range occurs. They make it easy to see if most values cluster around a center or spread out evenly. Use them especially when you want to show your audience anomalies, where the bulk of your data sits and what the typical range looks like.

**Best for**: Data shape, frequency distribution, spotting anomalies and typical ranges.

**Bin count starting point**: √n (square root of sample size), then adjust.

### Box Plot

Box plots show you the key characteristics of each group in one compact view. They reveal how values are spread out within each category and where the typical range falls. You can quickly spot which categories are most consistent and which have unusual outliers. Use them especially when you need to compare multiple categories side by side and want to quickly see which ones have the widest spread.

**Best for**: Comparing distributions across categories, spotting outliers, consistency analysis.

---

## Showing Parts of a Whole

When you need to show how individual components make up a total, these charts help your audience understand the composition at a glance. Use them for budget breakdowns, market share analysis, and survey responses where the relationship between parts and whole matters most.

### Pie / Donut Chart

Pie charts are best used to show how a whole is divided into a few clear parts. They work well when you have no more than four or five categories and one clearly stands out. When used thoughtfully, they can be effective. But they are best reserved for simple, high-level messages where one category dominates.

**Best for**: ≤5 categories, one dominant segment, simple high-level composition.

**Avoid when**: >5 categories, similar-sized segments, precise comparison needed.

### Treemap

Treemaps handle complexity that pie charts cannot. They use area to represent values across many categories simultaneously. They work well for hierarchical data where you want to see both the big picture and the details. Patterns become obvious through size and grouping. Use them especially when you need to explore nested categories and identify both the largest segments and their internal composition.

**Best for**: Many categories, hierarchical data, big picture + detail, nested composition.

---

## Exploring Relationships

When you need to find correlations, patterns, or outliers between two or more variables, these charts uncover connections that tables of numbers can't reveal. They're great for research analysis, performance versus cost comparisons, and identifying data clusters that point to deeper insights.

### Scatter Plot

Scatter plots are powerful tools for exploring relationships between two numerical variables. Each point represents an individual observation, making it easy to spot correlations, clusters, and outliers that raw numbers alone can't reveal. They're ideal for testing assumptions, identifying trends, and spotting unexpected patterns.

**Best for**: Two-variable relationships, correlations, clusters, outlier detection.

### Bubble Chart

Bubble charts add a third dimension to scatter plots by varying the size of each point. They let you explore relationships between three variables simultaneously. They reveal complex patterns that might be hidden in separate charts. Use them especially when you need to identify which data points are most important based on size while still seeing their position in the two-dimensional relationship.

**Best for**: Three-variable relationships, importance by size, complex multi-dimensional patterns.

---

## Showing Geographic Data

When your data has location components and geographic patterns matter to your analysis, these visualizations reveal spatial trends that other charts miss. Use them for regional performance analysis, demographic studies, and sales territory comparisons where location drives the story.

### Choropleth Map

Choropleth maps transform geographic regions into a data visualization by using color intensity to represent values. They're powerful for revealing spatial patterns and regional differences. They require careful normalization by population or area to avoid misleading conclusions. Use them especially when you need to identify geographic clusters or hotspots rather than just raw counts by region.

**Best for**: Spatial patterns, regional differences, geographic clusters/hotspots.

**Cuidado**: Sempre normalize por população ou área — valores absolutos em mapas são enganosos.

---

## Guia Rápido de Seleção

| Pergunta                                      | Gráfico                          |
|-----------------------------------------------|----------------------------------|
| Qual categoria é maior?                       | Bar / Column Chart               |
| Como o total se decompõe?                     | Stacked Bar / Column             |
| Como isso mudou ao longo do tempo?            | Line Chart                       |
| O que cresceu e o que encolheu no tempo?      | Area / Stacked Area              |
| O que mudou do antes para o depois?           | Slope Chart                      |
| Qual é o formato da distribuição?             | Histogram                        |
| Como as distribuições se comparam?            | Box Plot                         |
| Qual é a fatia de cada parte?                 | Pie (≤5) / Treemap (muitas)     |
| Existe correlação entre X e Y?               | Scatter Plot                     |
| Correlação com importância por tamanho?       | Bubble Chart                     |
| Onde estão os hotspots geográficos?           | Choropleth Map                   |
| Preciso de valores exatos e lookup?           | Tabela                           |
