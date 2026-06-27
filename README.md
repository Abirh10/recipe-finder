# 🍽️ Recipe Finder

A clean, fast recipe search app built with vanilla HTML, CSS, and JavaScript — no frameworks, no build tools. Search any meal or ingredient and get recipes pulled live from [TheMealDB](https://www.themealdb.com/api.php).

---

## ✨ Features

- 🔍 Search meals by name or keyword
- 🃏 Browse results as visual recipe cards
- 📋 View full recipe details — ingredients, instructions, and category
- ▶️ YouTube link for video walkthroughs (where available)
- 📱 Fully responsive — works on mobile and desktop

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Markup | HTML5 |
| Styling | CSS3 (CSS Variables, Grid, Flexbox) |
| Logic | Vanilla JavaScript (Fetch API) |
| Icons | Font Awesome 6 |
| Data | [TheMealDB API](https://www.themealdb.com/api.php) |
| Fonts | Playfair Display + Inter (Google Fonts) |

---

## 🚀 Getting Started

No install or build step needed.

```bash
git clone https://github.com/your-username/recipe-finder.git
cd recipe-finder
```

Then just open `index.html` in your browser — or use Live Server in VS Code for auto-reload.

---

## 📁 Project Structure

```
recipe-finder/
├── index.html       # App shell and layout
├── style.css        # All styling and theming
└── script.js        # Search logic, API calls, DOM rendering
```

---

## 🔌 API

This app uses the free [TheMealDB API](https://www.themealdb.com/api.php) — no API key required.

**Endpoint used:**

```
https://www.themealdb.com/api/json/v1/1/search.php?s={query}
```

Returns meal name, category, thumbnail image, ingredients, instructions, and YouTube link.

---

.
