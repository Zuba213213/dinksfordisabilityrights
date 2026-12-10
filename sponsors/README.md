# Sponsor logos

Drop logo files here as sponsors sign, then list them in `config.js`.

| Folder    | Tier                  | What shows on the site                     |
|-----------|-----------------------|--------------------------------------------|
| `gold/`   | Gold / Court ($1,000) | Large logo, one tile per court (3 max)     |
| `silver/` | Silver ($500)         | Small logo tile                            |
| (none)    | Bronze ($250)         | Business name only, typed into `config.js` |

## File rules

- **Format:** PNG with a transparent background is best. SVG, JPG and WebP also work.
- **Size:** at least 600 px wide for Gold and 400 px wide for Silver. Keep each file under 300 KB.
- **Name:** lowercase, no spaces, named after the business. Examples: `method360.png`, `moxie-pest-control.png`.

## Example entries in config.js

```js
gold: [
  {name:'Method360', logo:'sponsors/gold/method360.png', url:'https://method360.com'}
],
silver: [
  {name:'Moxie Pest Control', logo:'sponsors/silver/moxie-pest-control.png', url:'https://moxieservices.com'}
],
bronze: ['Alliance Mortgage Group', 'The Zubillaga Family']
```

- `url` is optional. Leave it out and the logo won't be a link.
- Each Gold sponsor you add fills one court slot. The "Only X of 3 available" badge counts down on its own, and the tier shows "Sold out" after the third.
