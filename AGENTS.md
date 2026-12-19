# Pokyny pro AI agenty – cardo-web

Platí pro Hermes, Codex, Claude Code i další modely. Pravidla vlastní Tomáš Vohradník; hlavní verze je ve skillu tomas-workflows na Mac Studiu.

## Nejdřív mozek, pak práce
1. Zavolej MCP nástroj `zacni_ukol(appka="cardo-web", ukol="…")` (server `tomas-tools`), nebo `tt zacni-ukol cardo-web "…"`. Vrátí listy, výtah pravidel, výsledky z Wiki a lístek.
2. Pomocníkovi dej zadání z `tt zadani-pomocnika cardo-web "…"` – ne vlastními slovy.
3. Pak pracuj nástroji `tt` (katalog `tt seznam`), ne ručními postupy.

## Projektové listy (přečti před prací)
- `~/.hermes/skills/tomas-workflows/references/project-cardo.md`
- `~/.hermes/skills/tomas-workflows/references/web-design-rules.md`

## Git
- Hlavní větev `master`. Tato kopie je sdílená: nepřepínej v ní větve, pracuj ve vlastním worktree z `origin/master`.
- Commit + push jen `tt git-hotovo <repo> <cesty…> -m "…" --listek <lístek>`: jen vlastní soubory, nikdy force, cizí rozpracované změny nech.

## Bez Tomášova výslovného ano nikdy
- nasazení na produkci (web, server, VPS, Wedos)
- App Store / TestFlight / odeslání ke schválení
- e-maily, zprávy a příspěvky jménem Tomáše
- roboti, TWS, LIVE účet, kapitál a limity (RobotFarm)
- mazání dat, force push, přepínání větví ve sdílené kopii
- útrata (reklamy, předplatné)

## Hotovo znamená
- testy prošly, změna ověřená na skutečných datech (u UI náhledy S/M/L/XL, světlý i tmavý),
- je na GitHubu (`ls-remote` = HEAD), hlášení česky a stručně: co, čím ověřeno, co zbývá.

_Vygenerováno `tt agents-md cardo-web` (šablona v ~/.local/share/tomas-tools); měň šablonu, ne ručně._
