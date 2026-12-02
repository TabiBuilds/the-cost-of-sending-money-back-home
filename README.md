# A Month of Sending

**An interactive data story about the hidden cost of sending money home.**

Live site: https://tabibuilds.github.io/the-cost-of-sending-money-back-home/

Remittance fees are tracked to the decimal. The extra shift worked to cover them, the sleep given up, and the feeling when you can't send are not. This piece follows Abena, a composite Ghanaian certified nursing assistant in Silver Spring, Maryland, through one month of sending money home.

INST760 Data Visualization, Project 2 (Fall 2026), University of Maryland. By Tabitha Ama Abeka.

## What you can do
1. **Listen** to voice notes from home (Mama, Kofi, Efua)
2. **See her budget** and where the $200 comes from
3. **Decide** who gets her $200 when the asks add up to $420
4. **Guess, then send**: watch 200 one-dollar bills lose the fee and exchange-rate margin
5. **Live her week** hour by hour as extra shifts eat into rest and sleep
6. **Explore** 100 senders, where stress lands in the body, the month she can't send, and the balance of burden and meaning
7. **See the research gaps** across 40 coded studies
8. **Make your own receipt**

## Data
| File | Source |
| --- | --- |
| `data/rpw_us_to_ghana_aug2025.csv` | World Bank Remittance Prices Worldwide, US → Ghana corridor, $200, collected Aug 2025 |
| `data/rpw_regions_q3_2025.csv` | World Bank RPW Issue 54 (Q3 2025) regional averages |
| `data/research_theme_counts.csv` | My extraction table of 40 studies on the human side of remittances |

Other figures: Western Union *The Value of Remittance* (2023, Australia & UK surveys; company data); Bahati & Waiswa (2026); BLS nursing assistant wages, Maryland (May 2024); PHI direct care workforce data; CDC study of long-term care workers; Trulia Silver Spring rents (June 2026). Abena is a composite: her budget and schedule are realistic estimates, not one person's life.

## Editing the text
All the story text can be edited in `index.html` (on GitHub: open the file, click the pencil icon, edit, then "Commit changes").
- **Headings and paragraphs** are in the HTML, each chapter marked with an `<!-- EDIT: chapter ... -->` comment.
- **Voice notes, Abena's thoughts, the family's asks, the typed messages and the tick boxes** are in one block near the top of the `<script>`, between `EDIT STORY TEXT HERE` and `END OF STORY TEXT`. Change only the words inside the quotes.

## Built with
HTML, CSS, JavaScript · [D3](https://d3js.org) · [Vega-Lite](https://vega.github.io/vega-lite/) · illustrations from [unDraw](https://undraw.co) (recoloured).

## Status
v2 (Checkpoint 5 development check). Next: real voice-note audio, stock photography, a Chartability accessibility audit.
