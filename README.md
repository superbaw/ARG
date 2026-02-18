# OUROBOROS — ARG Experience

> *"The snake that eats its tail knows neither beginning nor end. Only the circle."*

A fully self-contained Alternate Reality Game (ARG) inspired by Cicada 3301, built as a single-page HTML experience.

## 🌐 Live Demo

Deploy via GitHub Pages — see setup below.

## 🧩 Puzzles Overview

| Gate | Name | Type |
|------|------|------|
| I | The Watcher's Eye | Look-and-Say sequence |
| II | The Veil of Letters | Atbash cipher |
| III | The Buried Message | Acrostic steganography |
| IV | The Prime Sequence | Doubling-gap number pattern |
| V | The Last Riddle | Classic letter riddle |

## 📁 File Structure

```
ouroboros-arg/
├── index.html       ← Main ARG experience (self-contained)
├── README.md        ← This file
└── _config.yml      ← GitHub Pages config
```

## 🚀 Deploying to GitHub Pages

1. Create a new repository on GitHub (e.g. `ouroboros-arg`)
2. Upload all files in this folder to the repo root
3. Go to **Settings → Pages**
4. Under **Source**, select `Deploy from a branch` → `main` → `/ (root)`
5. Click **Save**
6. Your ARG will be live at: `https://yourusername.github.io/ouroboros-arg/`

## 🔑 Solution Guide

A built-in solution guide is accessible via the **⚿ SOLUTION GUIDE** button (bottom-right corner of the page), or by entering the **Konami Code**:

```
↑ ↑ ↓ ↓ ← → ← → B A
```

## ✏️ Customization

All puzzles, answers, and lore text are defined in the `<script>` section of `index.html`. To change answers, modify the `ANSWERS` array. To change the cipher word, update the `encodedWord` variable and its Atbash mapping.

## 📜 License

Free to use, remix, and distribute. Attribution appreciated but not required.

---

*OUROBOROS does not end. It only begins again.*
