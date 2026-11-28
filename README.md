# Crypto Calculator

A React web app with encoders/decoders for classical ciphers, mostly aimed at Russian-language puzzles and quests (e.g. Tarabar language, prison alphabet).

**Live demo:** https://s1mp0l.github.io/crypto-calculator/

## Features

One page per cipher, selected from the navigation (route `/:cipher`):

- Caesar (improved variant), Vigenere
- Tarabar language (Russian consonant swap)
- Prison alphabet
- Pair (keyed substitution) cipher
- Route transposition and column transposition
- Alphabet-offset decryption, "August" cipher helpers

Cipher implementations live in `src/utils/ciphers/` as plain TypeScript functions; the UI is `CipherContainer` plus `Navigation`.

## Tech stack

React 18, TypeScript, React Router 6, Create React App (`react-scripts` 5), deployed to GitHub Pages with `gh-pages`.

## Run locally

```bash
npm install
npm start          # http://localhost:3000
npm run build      # production build to build/
npm run deploy     # publish build/ to the gh-pages branch
```

## Status

Small working hobby project; no automated tests of its own.
