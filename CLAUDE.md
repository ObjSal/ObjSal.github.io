# CLAUDE.md

## Project Overview

Personal professional website for Salvador Guerrero, hosted on GitHub Pages.

- **URL**: [guerrero.vip](https://guerrero.vip)
- **Stack**: Pure HTML, CSS, JavaScript — no frameworks or build tools
- **Fonts**: Inter (sans-serif), JetBrains Mono (monospace) via Google Fonts
- **Theme**: Dark orange/Bitcoin-inspired palette (`--accent: #c47a1a`)

## Directory Structure

```
├── index.html          # Single-page site (all HTML, CSS, JS inline)
├── assets/
│   ├── profile.jpg     # Profile photo used in the hero section
│   └── icons/          # App icons (Graffito, Prime apps, ByteApps "B" mark)
├── bitcoin-gift-paper-wallet/  # Legacy GitHub Pages path redirects
│   ├── index.html
│   ├── sweep.html      # Forwards bill data (?wif= / #wif=) as fragment
│   ├── recover.html
│   ├── donate.html
│   └── faucet.html
├── dustpan/            # Legacy GitHub Pages path redirects → dustpan.byteapps.com
│   ├── index.html
│   ├── donate.html
│   ├── tools/qr-scanner.html
│   └── psbt-decoder/   # Embedded decoder; preserves ?query and #fragment
├── psbt-decoder/       # Legacy redirect → byteapps.com/psbt-decoder/
│   └── index.html
├── .claude/
│   └── launch.json     # Dev server config (Python http.server on port 8080)
├── .nojekyll           # Serve as pure static files (disable Jekyll)
├── .gitignore
├── LICENSE
├── README.md
└── CLAUDE.md
```

## Development

Run a local dev server:

```bash
python3 -m http.server 8080
```

Or use the Claude Code preview with the `static-site` configuration in `.claude/launch.json`.

## Key Sections

- **Hero**: Profile photo, name, title, tagline, social links
- **About**: What I Do, Interests, Education, Technologies cards
- **ByteApps**: Teaser for [byteapps.com](https://byteapps.com) — Graffito,
  one summary card for the six Passport Prime apps, Pi Tunnel, and a
  "See everything" link. Deliberately not a full copy: the Prime app cards
  live only on byteapps.com so the two sites don't drift. The nav bar,
  hero social row, and footer also link to byteapps.com.
- **Tools & Projects**: Personal open source project cards (Coinceal, PSBT
  Decoder, Dustpan, ...) linking to GitHub repos or live pages
- **Blog**: Articles from Medium (@ObjSal)
- **Games**: Game project cards (Impostor first)
- **Experience**: Professional timeline from LinkedIn

## Notes

- All content is static (no API calls or dynamic fetching)
- Profile data was sourced from LinkedIn, GitHub, Medium, and X
- The site is a single `index.html` file with all styles and scripts inline
- Responsive design with a mobile hamburger menu
- `.nojekyll` keeps GitHub Pages from running Jekyll so the
  redirect folders are served as plain static HTML
- Those redirects exist because GitHub does not redirect Pages sites after a
  repo transfer; old `objsal.github.io/…` paths stay alive here:
  - `bitcoin-gift-paper-wallet/` → [byteapps.com/bitcoin-gift-paper-wallet](https://byteapps.com/bitcoin-gift-paper-wallet/)
    ([ByteApps/bitcoin-gift-paper-wallet](https://github.com/ByteApps/bitcoin-gift-paper-wallet))
  - `dustpan/` → [dustpan.byteapps.com](https://dustpan.byteapps.com/)
    ([ByteApps/dustpan](https://github.com/ByteApps/dustpan))
  - `psbt-decoder/` → [byteapps.com/psbt-decoder](https://byteapps.com/psbt-decoder/)
    ([ByteApps/psbt-decoder](https://github.com/ByteApps/psbt-decoder))
