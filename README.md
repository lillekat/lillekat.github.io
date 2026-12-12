# lillekat.github.io

Hjemmesiden for Lille Kat, sociale programmeringsarrangementer på IT-Universitetet
i København: <https://lillekat.github.io>

Kattepasser? Start med [kattepasserhåndbogen](kattepasser/).

## Hvor ligger hvad

| | |
|---|---|
| `index.md` | forsiden, inkl. *Upcoming events* |
| `pastevents.md` | alle tidligere arrangementer med opgavelister, nyeste år øverst |
| `frolik.md` | Friends of Lille Kat: NCPC, WCFD, NWERC, Advent of Code |
| `kattepasser/` | håndbog, ReadIT-skabeloner, contestscraper |
| `archive/` | gamle sider, der ikke linkes til længere |
| `_layouts/`, `assets/` | layout, stylesheet, katten, ikoner |

Efter et arrangement: tilføj det nederst under det øverste år i `pastevents.md`
(brug contestscraper) og ret *Upcoming events* i `index.md`.
Til et nyt år: tilføj en ny `## 2027`-overskrift øverst og året i årslinjen lige under titlen.

## Se siden lokalt

    bundle install
    bundle exec jekyll serve

og åbn <http://127.0.0.1:4000>. GitHub Pages bygger og udgiver selv
siden, når man puffer til `master`.
