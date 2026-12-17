# Tag Along

**v2.7.16-beta** — *a shark research game*

A pro-shark conservation collection game.

You are a conservation scientist. Research each shark's habits, plan an
expedition (region, depth, bait, method), head out to sea, and tag one of every
species for your official collection book. Less *Jaws*, more careful field
science.

Built for sarah, who loves sharks. 🦈

## Play it

Play it live at https://cyan-fox-avery.github.io/tag-along/ — or open
`index.html` in a browser. On an iPhone or iPad, Share → Add to Home Screen
gives it its own shark icon.

No build step — just vanilla HTML, CSS, and JavaScript, like nature intended.

## The loop

1. **Research** — read short, dense, real field notes on each shark, and pin
   the one you're after.
2. **Plan** — choose region, depth, bait, and method. There's no target
   species: your research is your aim, and the sea decides who shows up.
3. **Dive** — watch the expedition play out through the porthole and the dive
   log, then tap the silhouette to see who came.
4. **Tag** — tag it, or just watch. Every shark is assigned a scientific
   research ID automatically; you can optionally give it a nickname too, and
   change nicknames later from the collection card.
5. **Collect** — every tagged shark gets a card in your collection book, with
   facts that go beyond the field notes. Follow your sharks on the Map as
   their satellite tags report in, and see real photos of their species in
   the Archive.

Between expeditions your cousin Sarah may text you on the Phone tab — her
special interest is sharks and she thinks you're the coolest. She celebrates
your tags and gently nudges you if you keep striking out. She's not a hint
system — she's family.

Tag all 50 to complete the book and earn the Master Shark Tagger certificate.

## Roster

50 species, each with a research dossier, Sarah chats, a tracking envelope,
and a Wild Archive entry. See the in-game field guide for the full list, or
[roster-catalogue.md](roster-catalogue.md).

Locations, depths, and diets are based on real species data. Ranges are
approximate — verify against a field guide before finalizing.

## Under the hood

- `index.html`, `style.css`, `script.js` — the game.
- `*-data.js` — sharks, map, Sarah's messages, the Archive, achievements.
- `test-suite.js` — headless checks. Run `node test-suite.js`; it should end
  with `ALL TESTS PASS`. Bump the version check there with `VERSION`.
- [CHANGELOG.md](CHANGELOG.md) — every release, newest first.
- [NEXT-UP.md](NEXT-UP.md) — what's queued.
