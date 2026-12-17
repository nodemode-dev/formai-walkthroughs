# FormAI Walkthroughs Wiki

FormAI Walkthroughs is not an app. It is the public home of two things that go with the Form family's walkthrough videos: `NOTICE.md`, the single full credit file for every walkthrough video (what stock and on-screen media each video uses, where, under which licence, and from whom), and `Grogo_Pause_the_scroll_power_up_the_mind-shareable.fdec`, the FormDeck project of the example deck built in the FormDeck walkthrough, shared so viewers can open it in FormDeck. The videos themselves, their build tooling and the owner's opening and ending cards are not in this repository; the notice refers to the cards by the owner's own paths (brand/intros and brand/endings) in another workspace.

**Current version:** not versioned (no version file and no tags; the content on `main` is current, last changed at commit `34317a3`) · **Stack:** Markdown and one FormDeck package · **Platforms:** none to run; the deck opens in FormDeck on macOS, Windows, Linux and Android

## Status at a glance

| Item | State |
|---|---|
| `NOTICE.md` | Current: one section per walkthrough video, from FormAT to FormWeb, plus FormDeck and the "Not stock" list |
| The shared FormDeck deck | Current: 31 slides, 26 media files in the package; its metadata names FormDeck v0.20.0 as the app that made it, and the video was filmed with FormDeck v0.38.1 |
| Videos for apps added after the last round | **Not covered here**: a video with no section in `NOTICE.md` has no credits yet |
| Checks | **None**: the repository has no CI; the `wiki` workflow only publishes this wiki |

## Where to go

- What each file holds and how it is laid out: [[Contents]]
- Adding a video's credits, updating the deck, and how to change this repository safely: [[Changing-This-Repository]]
- Branches and pull requests: `.docs/BRANCHING.md`

## Editing this wiki

The source of truth is the `.docs/wiki/` folder in this repository. Edit the pages there on a `docs/*` branch and merge them through a pull request. The `wiki` workflow (`.github/workflows/wiki.yml`) publishes `.docs/wiki/` to the GitHub wiki on every push to `main` that touches it, so direct edits in the GitHub wiki UI are overwritten at the next publish. The GitHub wiki must have one page created by hand once before the first publish.

Formatting rule for every page: no emoji, no em dash (use the interpunct `·`, a comma, a colon or parentheses), versions written with dots as `v1.2.3`, times in US Eastern.
