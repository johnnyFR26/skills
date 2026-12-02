# Color Palettes

Choose palettes that match data type, make room for gray, and serve the reader.

Color is a channel for meaning. It guides attention. It sets tone. It encodes quantity and categories. Used well, it reduces cognitive load and speeds up comprehension. Used poorly, it introduces bias and noise.

---

## Communication and Storytelling

Color can name, group, rank, and warn. It should match the question the chart answers.

- **Highlight** with a single accent color and keep the rest neutral
- **Group** with a shared hue and vary lightness within that hue for subseries
- **Order** with a monotonic ramp so larger values look darker or more intense
- **Contrast** with complementary hues only when the message needs conflict or balance

---

## Types of Color Palettes

### Sequential

Use for ordered measures such as rates, counts, or intensity. The ramp should be uniform in perceived steps. Avoid ramps that change hue in a way that pretends to show structure that does not exist.

| Palette               | Use Case                                     |
|-----------------------|----------------------------------------------|
| Viridis Sequential    | Perceptually uniform across the range        |
| Blues Light→Dark      | Good for density or rates                    |
| Magma Sequential      | Works on dark backgrounds                    |
| Neutral Gray Ramp     | Quiet base for magnitude without hue bias    |

### Diverging

Use for deviation around a reference value such as zero, target, or average. The two arms should be symmetric in lightness and saturation so equal distance from the center reads as equal magnitude. Keep the midpoint visible with a pale neutral.

| Palette               | Use Case                                     |
|-----------------------|----------------------------------------------|
| Blue ↔ Red (RdBu)    | Deviations around a midpoint                |
| Brown ↔ Teal (BrBG)  | Balanced cool and warm                       |
| Purple ↔ Green (PiYG) | When red and green would confuse            |

### Qualitative

Use for categories where order does not matter. Each color should carry about the same weight.

| Palette               | Use Case                                     |
|-----------------------|----------------------------------------------|
| Okabe–Ito (8)        | CVD friendly and distinct                    |
| Tableau 10           | Strong default for many categories           |
| Muted Nature (6)     | Good when tone should be calm                |

---

## Accessibility and Inclusivity

Not everyone can distinguish groups by color alone. Use color vision–friendly palettes, and add other differentiators like patterns, markers, or major ticks so meaning is still clear without color.

**CVD-Friendly Choices**:
| Palette               | Use Case                                     |
|-----------------------|----------------------------------------------|
| Okabe–Ito (8)        | CVD friendly and distinct                    |
| Blue ↔ Orange        | Two-class and bivariate legends              |
| Cividis Sequential   | Uniform steps with limited hue shift         |

**Regras de acessibilidade**:
- Mantenha contraste forte no texto — verifique com Coolors Contrast Checker
- Visualize em simulador de visão de cores antes de publicar
- Nunca dependa apenas de cor para transmitir significado — use padrões, markers, ou labels

---

## Practical Application Guidelines

1. **Start with gray** — Gray is the baseline. It carries structure without competing with the message. Avoid gray with heavy warm or cool cast unless dictated by theme.
2. **Decide the role of color** — Highlight, group, order, or contrast.
3. **Pick the palette type** — Sequential for ordered values, diverging for deviation, qualitative for categories.

---

## Guia de Decisão — Qual Paleta Usar

| Tipo de Dado                                | Paleta                | Exemplo                        |
|--------------------------------------------|-----------------------|--------------------------------|
| Valores crescentes (rate, count, density)  | Sequential            | Viridis, Blues                 |
| Desvio de referência (acima/abaixo target) | Diverging             | RdBu, BrBG                    |
| Categorias sem ordem                        | Qualitative           | Okabe-Ito, Tableau 10         |
| Destacar 1 série vs. contexto              | Accent + gray         | Azul forte + cinza claro      |
| Dados sensíveis (mortes, perdas)           | Paleta sóbria         | Neutros, sem cores vibrantes   |

---

## Reference Tools

- **[Viz Palette](https://projects.susielu.com/viz-palette)** — Preview your palette on different chart types before you present
- **[IBM Carbon Design System](https://carbondesignsystem.com/data-visualization/color-palettes/)** — Professional palettes with hex codes
- **[Datawrapper Academy](https://academy.datawrapper.de/article/140-what-to-consider-when-choosing-colors-for-data-visualization)** — Color rules for business charts
- **[Coolors Contrast Checker](https://coolors.co/contrast-checker)** — Verify text contrast accessibility
