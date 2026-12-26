# Meu Cofrinho: notes for agents

- `public/index.html` is the owner's uploaded site, published byte for byte. It is a **minified, compiled** React + Tailwind bundle with inlined fonts and images. The original source is not in this repo.
- `netlify.toml` only sets the publish directory (`public`). There is no build command and no `package.json`.

## Conventions

- For small changes, make targeted string replacements in the bundle and confirm each match is unique. For larger features, ask the owner for the original source, or agree on a rebuild first.
- Lines are hundreds of KB long and contain base64 data. Strip the data URIs before printing any of the file.
- UI text is pt-BR first, with an inline English counterpart: `i(\`pt\`, \`en\`)`.

## Behaviour to know

- Routing uses the URL hash (`#/metas`, `#/responsaveis/tarefinhas`), so no SPA redirect is needed.
- App state is stored in `localStorage` under `meu-cofrinho-v1`. Keep that key and its shape compatible, or users lose their data.
- Money amounts are integers in cents.
- The parents' password is a per-browser gate, not real authentication.
