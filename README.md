# tvapp

Plain text list of ad names for a personal TV app. The app reads `rules.json` from this page. It holds no code and no personal data.

## Changing rules.json

- Raise `revision` with every change, or TVs ignore it.
- Keep all five keys and add no others. The app rejects the whole file if anything is wrong.
- Names must match `^[A-Za-z][A-Za-z0-9_]{0,63}$`, with up to 100 names in each list.
- `removeFields`: data fields to remove. `removeItems`: tiles and banners to remove. `stopRemoving`: names built into the app that it should stop removing.
- Empty lists mean the app uses only its built-in rules.
- After a change, wait about 5 minutes, then close and reopen the app. It shows the revision it is using.
