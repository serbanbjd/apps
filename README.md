# Our apps

One shared list of Serban's apps (Teelsy, Shtenko, Ploker, Velvet). Each app's website
shows a "More from us" section built from it, leaving itself out. Edit `apps.json` here and
every site picks the change up within about an hour, with no redeploys.

Published with GitHub Pages:

- List: `https://serbanbjd.github.io/apps/apps.json`
- Logos: `https://serbanbjd.github.io/apps/logos/<id>.<png|svg>`

GitHub Pages sends `Access-Control-Allow-Origin: *`, so browsers can fetch the list from any site.

## Format

```json
{
  "version": 1,
  "apps": [
    {
      "id": "teelsy",
      "name": "Teelsy",
      "url": "https://teelsy.school",
      "logo": "https://serbanbjd.github.io/apps/logos/teelsy.png",
      "pitch": { "en": "One line in English.", "ro": "Un rând în română." }
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `version` | Format version, currently `1`. New fields may be added; readers ignore what they don't know. |
| `id` | Stable lowercase id. Each site leaves out the entry with its own id. |
| `name` | Display name. |
| `url` | The app's website (https), or `null` to hide the app everywhere. |
| `logo` | https URL of a square image (in `logos/`), or `null`; sites show the name's first letter instead. |
| `pitch` | One line per language code. `en` is required and is the fallback. |

The order of `apps` is the order shown.

## Adding an app

1. Add a square logo to `logos/` (SVG, or PNG at least 256px).
2. Add an entry to `apps.json` with an English and a Romanian pitch.
3. Give the new app's project the brief that tells it how to show this list.
