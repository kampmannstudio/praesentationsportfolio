# Præsentationsportfolio

Åbn `index.html` i en browser. Sitet er skrevet i HTML og CSS uden frameworks og libraries.

## Brug af AI

Claude har lavet layout, kode og udkast til tekster. Jeg har valgt projekter, farver og stil, leveret materialet og rettet indholdet.

## Billeder

Eksportér som WebP eller JPG, cirka 1600 px brede og helst under 200 KB. Læg dem i `img/`, og ret `src`, `width`, `height` og `alt`.

## Filer

| Fil | Indhold |
|---|---|
| `index.html` | Forside, projekter og kompetencer |
| `om.html` | Om mig |
| `projekter/` | En side pr. projekt |
| `css/style.css` | Al styling, farver øverst |
| `video/` | Kortfilmen uden lyd |
| `fonts/` | Familjen Grotesk med licens |

## Valg i koden

- **Mobile first:** grundstilen gælder mobil. Media queries ved 40rem og 60rem tilføjer kolonner.
- **CSS-variabler:** farver og afstande styres ét sted i `:root`.
- **Grid og flexbox:** grid til sidens kolonner, flexbox til menuen.
- **Fotos på forsiden:** et grid med to kolonner. Det første billede fylder begge kolonner.
- **Tilgængelighed:** semantiske elementer, synlig tastaturfokus, alt-tekster og link forbi menuen.

## C.R.A.P.

- **Contrast:** navy mod hvid og lilla. Den store navy flade øverst fanger øjet først. Store, fede overskrifter mod almindelig brødtekst.
- **Repetition:** samme farver, skrift og sideopbygning på alle sider.
- **Alignment:** alt følger samme venstrekant og samme kolonner.
- **Proximity:** billede, titel og tekst står tæt i hvert projekt, med mere luft mellem projekterne.
