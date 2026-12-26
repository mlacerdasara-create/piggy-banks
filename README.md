# Meu Cofrinho

A colourful piggy-bank app for children, in Brazilian Portuguese (with an English/USD option). Children record money saved and spent, create goals, follow chores and solve money challenges. A password-protected parents' area manages chores, allowance, goals and prizes.

## Technologies

- React and Tailwind CSS, already compiled into one self-contained file, `public/index.html` (scripts, styles, fonts and images are all inside it)
- Browser `localStorage` for data; there is no server or database
- Netlify static hosting, with no build step

## Run locally

Open `public/index.html` in a browser.

## Data

Each browser keeps its own data. It is not shared between devices, and clearing the browser's site data erases it. The parents' password protects only the browser it was created in.
