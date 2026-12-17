# Changing This Repository

There is no build, no test and no CI here: correctness is the careful reading of each credit against its source. This page is the procedure.

## How other repositories use it

Nothing in the Form family's code reads this repository. The walkthrough videos link to it as their credit file, and the FormDeck walkthrough points viewers to the shared deck. The app repositories each keep their own `NOTICE.md` and demo credits files, which the sections here quote.

## Adding a walkthrough's credits

1. Add a `## <App> walkthrough` section in its alphabetical place, with the same three sub-sections the others have: **Stock used in the video**, **Seen on screen from the app** (or **from the app's demo**), and **Opening and ending cards**.
2. Credit every stock item with its author, source, licence, where it is used (times) and what was changed. An item already used by another video goes under "Stock used in several videos" with the new video's times added, not repeated in the new section.
3. Quote the app's own credits for what is on screen, with their tables, from the commit that was filmed, and name that commit.
4. Use only royalty-free, CC0 or public-domain stock under a licence already in the **Licences** table, or add the licence to the table first. The FormDeck deck's permission covers that video and deck only.
5. Do not state a count of videos or apps: the notice lists sections and names later additions instead (commit `1f2b5f3`).
6. Commit as `nodemode-ai <mackin@nodemode.ai>` with no attribution lines, on a `docs/*` branch, and merge with a merge commit.

## Changing the shared deck

The deck file is a binary package; change it in FormDeck, save, and replace the file whole. Then update the FormDeck section of `NOTICE.md` so its slide numbers and counts match the deck.json inside the package (read them from the package; the notice once said 26 slides when the file had 31). Never add material to the deck that the grogo.com approval does not cover.

## Rules

- No emoji, no em dash in Markdown; times in US Eastern.
- Keep links to each licence and source page; a credit without its source is not a credit.
- Everything here is public: name no private person, machine, token or project beyond what the notice already states with permission.

## Related

[[Home]] · [[Contents]]
