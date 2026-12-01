# Party Games

Small party games built as Claude apps (claude.ai Artifacts).

## Would You Rather

`would-you-rather/index.html` is a 70s game-show style "Would you rather" generator.

- **Three modes:** Family (all ages), Tough stuff (hard adult choices, nothing sexual or dark) and Spicy (18+, flirty and suggestive, with an age check).
- **Claude writes the questions** in batches of four. Each option has a thumbs up and down; recent likes and dislikes for that mode go into the prompt so new questions lean toward what you like.
- **New question** asks Claude for a fresh pair. **Remix** keeps any option you liked and pairs it with a new rival from options you've already seen.
- **Copy** and **Text it** share the question as "Would you rather X, or Y?".
- Votes are saved per person in the artifact's database, with a copy in browser storage.
- If Claude isn't available (for example when the file is opened straight from disk), it falls back to about 20 built-in options per mode.

Live app: https://claude.ai/artifact/K2H8QE94LHTcdm9F5S5FHf

### How it's published

The file is page content for a Claude Artifact: the claude.ai publisher wraps it in the doctype/head/body skeleton. It declares the `sample` (ask Claude), `db` and `user` runtime capabilities. To update the live app, republish this file to the same artifact.
