# Contents

The repository holds two files and this wiki. This page says how each is laid out, so a change lands in the right place.

## Layout

| Path | What it is |
|---|---|
| `NOTICE.md` | The single full credit file for all the Form walkthrough videos |
| `Grogo_Pause_the_scroll_power_up_the_mind-shareable.fdec` | The FormDeck project of the FormDeck walkthrough's example deck, about 28 MB |
| `.docs/wiki/` | This wiki |
| `.docs/BRANCHING.md` | Branches and pull requests |
| `.github/workflows/wiki.yml` | Publishes this wiki |

## NOTICE.md

The notice is one long Markdown file, written so an item is credited once:

1. **Opening statement and policy.** Only royalty-free, CC0 or public-domain material is used, with one stated exception: the FormDeck video's example deck uses content from grogo.com, approved by a co-founder of the company for that video and deck only.
2. **Licences.** A table of every licence used (Mixkit Stock Video and Music Free Licenses, Pixabay, Unsplash, CC0 1.0, Pexels, CC BY 4.0, public domain on Wikimedia Commons, Apache-2.0, SIL OFL 1.1, and the permission of Grogo), with whether attribution is required and the key restrictions.
3. **Stock used in several videos.** Items shared across videos (the keyed-laptop B-roll, the click sound, the music tracks), each credited once with every video and time it appears.
4. **Opening and ending cards, all videos.** The shared terms of the owner's cards.
5. **One section per walkthrough**, in alphabetical order of the app (FormAT, FormCel, FormCut, FormDAM, FormDeck, FormDesign, FormEncoder, Form.ext, FormLit, FormMCP, Form.md, FormPath, FormPDF, FormPortal, FormRef, FormSkills, FormTools, FormTray, FormTxt, FormVFX, FormVis, FormWav, FormWeb). Each has:
   - **Stock used in the video**: a table (item, author, source, licence, where used), a credit line per item with what was changed, and a pointer to shared items;
   - **Seen on screen from the app** or **from the app's demo**: what the app showed while filmed, quoting the app's own credits files with their tables kept;
   - **Opening and ending cards**: the card files, the repository and commit filmed, and the third-party media the opening shows.
6. **Not stock.** The narration voice (Kokoro-82M, Apache-2.0, or the owner's own voice), the fonts, the owner's own cards, icons and sounds, the apps' interfaces, and on-device models that ran while filming.

## The FormDeck package

`Grogo_Pause_the_scroll_power_up_the_mind-shareable.fdec` is a FormDeck package: a zip whose first entry, mimetype, holds application/x-formdeck, then deck.json (format formdeck/deck, format version 1) and a media folder. These are entries inside the package, not files in the repository. This deck has 31 slides in 5 sections, 22 layouts on one master, FormDeck's built-in "Playtime" template (id `kids`), and a 960 by 540 page. Its deck.json lists 13 media entries; the package's media folder holds 25 files (21 pictures and 4 videos), named by content hash. Two of the videos are earlier clips that no slide shows. FormDeck's own format contract is `docs/FORMAT.md` in the FormDeck repository. The deck's content comes from grogo.com with the company's approval, apart from six app screenshots from the store listings on slides 27 and 28, as the FormDeck section of `NOTICE.md` credits slide by slide; that approval does not license reuse beyond this deck and video.

Open it with FormDeck (File, Open). It is shared as a finished example, not as a template to build on commercially.

## Related

[[Home]] · [[Changing-This-Repository]]
