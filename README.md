# Severe Weather Spotter Quiz

AppADay 224. Learn to read a storm the way trained spotters do. Twelve hand-drawn storm features (wall cloud, shelf cloud, roll cloud, scud, mammatus, funnel cloud, rain-free base, overshooting top, anvil, hail shaft, RFD clear slot, gustnado), each with what you see, where it sits, why it matters and a spotter clue.

- **Learn**: a card for each feature with a large illustration and look-alike links.
- **Quiz**: ten mixed questions (name it from a picture, from a description, or choose between two look-alikes). Features you miss come up more often.
- **Drill**: ten two-choice look-alike questions; every answer shows the tell that separates the pair.
- **Review**: a deck of the features you miss, plus accuracy by feature.
- **Safety**: what to report, how to report it, and staying safe. This app is a study aid, not official training; take SKYWARN training from your local National Weather Service office.

Single file, no dependencies besides Google Fonts. Progress stays on your device (localStorage keys `appaday.224.stats` and `appaday.224.settings`). All art is drawn in code; no photos.

Tests: `node test.js` (core logic) and `node ../tests/e2e.js` (Playwright, port 8225). Back to the [AppADay portfolio](https://augustineiacopelli.github.io/appaday/).
