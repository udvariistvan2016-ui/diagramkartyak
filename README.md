# Diagramkártyák

Három interaktív diagramtípus, mindegyik **egyetlen önálló HTML-fájlban**, külső könyvtár nélkül. A kártyákat a Fable-lel dolgoztam ki, és a bennük lévő prompttal és specifikációval bárki újra elkészítheti őket a saját Claude Opusával.

**Élő bemutató, videók:** [data-and-ai.hu/diagramkartyak](https://data-and-ai.hu/diagramkartyak/)

| | Kártya | HTML | Markdown |
|---|---|---|---|
| ![](kepek/01-domborzati-hoterkep.jpg) | **01 · Domborzati hőtérkép** – nap × óra hőtérkép, amelyben a magasság ugyanazt az értéket mutatja, mint a szín. Egy gombbal torzításmentes 2D hőtérképpé lapul, sima vagy cellás változatban. | [HTML](kartyak/diagram-01-domborzati-hoterkep.html) | [MD](kartyak/diagram-01-domborzati-hoterkep.md) |
| ![](kepek/02-rajzas-diagram.jpg) | **02 · Rajzás-diagram** (beeswarm) – minden elem egy pötty, a pöttyök fizikailag ütköznek, így a sűrűsödés kirajzolja az eloszlást. Csoportváltáskor animáltan átrendeződnek. | [HTML](kartyak/diagram-02-rajzas-diagram.html) | [MD](kartyak/diagram-02-rajzas-diagram.md) |
| ![](kepek/03-3d-halozat.jpg) | **03 · 3D hálózat** – termékkategóriák kosár-együttelőfordulása térben, erőmodellel. Forgatva a csoportok szétválnak, kijelölve csak egy termék kapcsolatai maradnak. | [HTML](kartyak/diagram-03-3d-halozat.html) | [MD](kartyak/diagram-03-3d-halozat.md) |

## Mi van egy kártyában

A HTML maga a dokumentáció: töltsd le, és nyisd meg a böngészőben.

- **Élő diagram** – forgatható, átváltható, tooltippel, palettaváltóval, világos és sötét témában.
- **Mit mutat, mikor jó, mikor nem** – és mi lett más, mint a Fable-referenciában.
- **Hogyan készül** – 6 lépésben.
- **Adatbemenet** – JSON-szerződés és T-SQL példa.
- **Specifikáció, elfogadási lista, buktatók** – LLM-nek és skillnek is.
- **Prompt az újrageneráláshoz** – másolás gombbal, Opushoz.
- **Core-kód** – ugyanaz, ami a lapon fut (`<script id="core">`).
- **MD-változat** – ugyanez a csomag markdownként (`kartyak/*.md`), például egy Claude-skill `references/` mappájába vagy wikibe.

## Használat

1. Nyisd meg a HTML-t, és nézd meg, mit tud.
2. A saját adatodhoz: az **Adatbemenet** rész JSON-szerződésére alakítsd az adatot, vagy add oda a kártya **promptját** (vagy az MD-t) a Claude-nak a saját adatleírásoddal.
3. Skillhez: tedd az MD-t a skill `references/` mappájába.

A példák számai kitaláltak.

## Készítette

Udvari István, Data Analyst, Claude-dal (Fable 5.2 + Opus 5.5) · 2026. 11. 10. · [data-and-ai.hu](https://data-and-ai.hu/)

## Licenc

[MIT](LICENSE)
