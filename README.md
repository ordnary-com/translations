<img src="https://raw.githubusercontent.com/ordnary-com/.github/main/profile/ordnary-mark.png" alt="Ordnary" width="72">

<a href="https://github.com/ordnary-com/translations/actions/workflows/sync.yml"><img src="https://github.com/ordnary-com/translations/actions/workflows/sync.yml/badge.svg" alt="Sync"></a>
<a href="https://github.com/ordnary-com/translations/actions/workflows/check.yml"><img src="https://github.com/ordnary-com/translations/actions/workflows/check.yml/badge.svg" alt="Check"></a>
<a href="https://discord.ordnary.com"><img src="https://img.shields.io/badge/Discord-join-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>

This repository holds the text of Ordnary's products in 30 languages. Every label, button and message you see in a product, in every language, comes from a file here. If something reads wrong, sounds unnatural or is missing in your language, you can fix it with a pull request.

English is written in the products themselves and arrives here automatically. Everything else is translated here, by Ordnary and by anyone who wants to help.

## Overview

| Folder | Product | Source |
| --- | --- | --- |
| [`accounts`](accounts) | Ordnary ID: signing in, signing up and the Account Center | [`ordnary-com/identity`](https://github.com/ordnary-com/identity), `apps/accounts/locales` |
| [`web`](web) | The Ordnary website, ordnary.com | [`ordnary-com/web`](https://github.com/ordnary-com/web), `apps/frontend/locales` |

Each folder has one file per language, named by its language code: `nl.json` for Dutch, `de.json` for German, and so on. `en.json` is the English source text. [`products.json`](products.json) lists which product each folder belongs to.

## How to help

1. Open the file for your language, for example [`accounts/nl.json`](accounts/nl.json).
2. Edit it on GitHub with the pencil icon, or fork the repository.
3. Change the text you want to improve and open a pull request.

[CONTRIBUTING.md](CONTRIBUTING.md) explains the rules: what to keep exactly as it is, such as keys and placeholders, and how to write so it reads naturally.

## How it gets into the products

```
product repository  ── every hour: English and new keys ──►  this repository
this repository     ── on every release ──►                  the product
```

- **Sync.** Every hour, [`sync.yml`](.github/workflows/sync.yml) copies new English text and new keys from the product repositories ([`scripts/sync.mjs`](scripts/sync.mjs)). Existing translations here are never overwritten.
- **Release.** When a product is released, it takes the latest translations from this repository. A merged improvement goes live with the next release.
- **Fallback.** Text that isn't translated yet shows in English.

## Checks

[`check.yml`](.github/workflows/check.yml) runs [`scripts/check.mjs`](scripts/check.mjs) on every pull request and on `main`. A file passes when it:

- is valid JSON
- has no keys that English doesn't have
- keeps every placeholder, such as `{days}`
- contains no HTML

After the checks pass, someone at Ordnary reviews the change.

## License

Translations are published under the [MIT License](LICENSE). By contributing, you agree to publish yours under it too.
