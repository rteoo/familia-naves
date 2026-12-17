# Família Naves

<p align="center">
  <img src="favicon.svg" width="128" alt="Família Naves icon">
</p>

<p align="center">
  A static genealogical atlas of the Naves family: a family tree by family nucleus, a
  historical compilation under review and an illustrative migration map, with no build step.
</p>

The atlas covers the thirteen generations available, from the first generation of the
research to the current descendants in Anésia's line. It brings together the tree by family
nucleus, the historical compilation under review and the illustrative migration map. Live at
**[familia-naves.vercel.app](https://familia-naves.vercel.app)**.

## Highlights

### Family tree (`/arvore`)

- Genealogy centered on one person, with parents, relationships and children grouped by
  parentage.
- The 13 available generations are reachable by search and by generation; searches ignore
  accents.
- Navigation with individual links and browser history; the page uses native scrolling and
  zoom.
- Relatives, spouses, previous relationships and deceased people are identified.
- Family sources are kept apart from historical claims.
- `/linhagem` uses the same explorer with a historical introduction; `/arvore_naves.html`
  keeps the detailed reading of the compilation.
- No build, package installation or external services at runtime.

### Migration map (`/mapa`)

- Illustrative route: **Portugal → São Paulo → Minas Gerais → Goiás**.
- Interactive timeline with historical context for each generation.
- Click the places on the map or the timeline items to activate each stage.

## Quick start

Run the site locally with the same routes as Vercel by running `python3 serve.py` from the
repository root and opening port 8000 in the browser. It needs only Python 3, with no package
installation or build. Use `--port 8001` to choose another port.

## Repository layout

```
index.html                  home page: branches, the family meeting and sources
familia.html                /arvore and /linhagem: the genealogy explorer
arvore_naves.html          /arvore_naves.html: the historical compilation under review
mapa_migracao_naves.html   /mapa: map and timeline
assets/                    atlas.css and the other styles, scripts and fonts
scripts/check-site.mjs     browser checks
serve.py                   local server with the routes declared in vercel.json
vercel.json                Vercel route configuration
DESIGN.md                  design direction
```

## Line of descent in the historical compilation

This table summarizes the compilation and does not authenticate its links. Divergences in
identity, dates and places appear on the `/linhagem` page.

| Generation | Name | Period | Place |
|---------|------|---------|-------|
| 1ª | João de Almeida Naves + Maria da Silva Leite | c. 1653 | São Paulo, SP |
| 2ª | Florência da Silva Naves + Domingos Lopes da Silva | c. 1676 | Santana de Parnaíba, SP |
| 3ª | João de Almeida Naves (neto) + Luzia Moreira da Fonseca | c. 1715 | Lavras, MG |
| 4ª | João Naves Damasceno + Anna Vittoria de São Thomé | c. 1760 | Lavras, MG |
| 5ª | Manoel Antônio Naves + Anna Rosa Sampaio | c. 1805 | Bom Sucesso, MG |
| 6ª | Umbelina Rosa Naves + Francisco de Paula Naves | c. 1831 | Bom Sucesso, MG |
| 7ª | Américo Brasiliense Naves | c. 1868 | Uberlândia, MG |
| 8ª | Messias Brasiliense Naves | c. 1883 | Uberlândia → Morrinhos, GO |
| 9ª | Anésia Naves + Antônio Alves da Silva | 1932 / 1926 | Morrinhos → Quirinópolis, GO |
| 10ª | Gilmar Alves da Silva | 1958 | Quirinópolis, GO |
| 11ª | Fábio, Brunno e Rodrigo | 1985–1990 | Goiânia/Quirinópolis, GO |

## Sources

- Newsletter **"Notícias de Naves"**, Goiânia, GO (issues 142, 251, 257)
- Cartório de Órfãos de Parnaíba, inventory no. 473 (João de Almeida Naves)
- Lênio Luiz Richa, *"Almeida Naves"*, Genealogia Brasileira, *Os Títulos Perdidos*
- [Blog do Jales / Editora Naves](https://editoranaves.com.br/)
- Family confirmations received on 11.11.2026; local notes in `sources/` (a folder ignored by
  Git). The site presents the links supplied without considering the list provably
  exhaustive.

## Interface

The site has its own genealogical atlas identity: cobalt diagrams, warm paper, large
typography and numbered family chapters. It loads no shared design system. Presentation
lives in `assets/atlas.css`; typography uses local system fonts. Paper is the default, with
an optional dark appearance retained across routes. See [DESIGN.md](DESIGN.md).

## Data safety and privacy

The `sources/` folder with the family's local notes is ignored by Git (see `.gitignore`) and
stays out of the published site.

## Develop and build

There is no build. Browser checks: `node scripts/check-site.mjs` uses an existing Chrome
installation and Node 22+; no npm packages are needed. Set `CHROME_PATH` if Chrome is
elsewhere. The check starts an isolated local server and browser profile and cleans both up.
It exercises family relationships, search, filters, route navigation, themes, historical
generation navigation, map selection and responsive overflow.

## Releasing

The site is hosted on **Vercel** and deploys automatically on every push to the `main`
branch. Routes are declared in `vercel.json`.

## License

No license file is included, so all rights are reserved. Research: Nilson N. Naves. Original
creation: Jales Naves. Editora Naves, 2025.
