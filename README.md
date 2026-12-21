# myOpenings – Chess Opening Statistics

Free tool by **Every-Soft** to track how your chess openings actually perform.

**Live:** https://every-soft.github.io/myopenings/

## What it does

- Complete opening database as a tree: **White / Black → first move (e4, d4, c4, Nf3, other / against e4, against d4, other) → opening → variations**, expandable and searchable.
- 160 openings and 815 variations included, from the Ruy Lopez, Sicilian, French and Caro-Kann to the Dutch, Grünfeld, London System, Bird and Sokolski.
- Record results at every opening and variation with **+Win / +Draw / +Loss** buttons (and −W/−D/−L to correct). Scoring is points for:against — win 1-0, draw 0.5:0.5, loss 0-1 — with games, **wins, draws and losses** (rolled up from all sub-variations), score and **win percentage** shown at every opening and variation and calculated automatically.
- Results roll up: variation results count toward their opening and further up the tree, plus any results you enter directly at a level.
- A **note field** at every opening and variation for plans, traps and ideas.
- **Add your own** opening or variation anywhere if something is missing; custom entries can be deleted, built-in entries can have their statistics and note cleared.
- Search across all names with highlighting.
- **Position preview:** click an opening or variation (or its ♞ button) to see the defining position on a small chessboard, with ECO code, database name and move sequence; the last move is highlighted and the board is flipped in the Black repertoire. Entries without their own line show the parent entry's position, labelled as such. Opening lines come from the [lichess-org/chess-openings](https://github.com/lichess-org/chess-openings) dataset (CC0).

## Languages

Interface in **English (default), Deutsch, Español, Français, Italiano, 中文, हिन्दी (Hindi) and Русский (Russian)** — switch at the top, your choice is remembered. Opening names are proper names and stay in English, with the German name shown in parentheses where useful (e.g. "Caro-Kann Defense (Caro-Kann-Verteidigung)"), so search finds both.

## Your data

No account, no login, no tracking. Statistics, notes, custom entries and language choice live only in your browser's local storage. Clearing browser data deletes them, so use **Export backup** now and then; **Import backup** restores a JSON file.

## Run it

Open the live page above, or download `index.html` and open it in any browser. One file, no dependencies, works offline after download.

## Support

If myOpenings helps your repertoire, you can donate via PayPal: https://www.paypal.me/MLehnen611

## License

MIT — see [LICENSE](LICENSE). Copyright (c) 2026 Every-Soft.
