# MacroForge — Nutrition Dashboard

A fast, lightweight nutrition tracking dashboard for logging meals and monitoring macronutrient targets.

## Features

- **Custom Macro Targets** – Set daily calorie, protein, carb, and fat goals
- **Flexible Macro Split** – Calculate targets based on percentage splits (e.g., 40% protein, 35% carbs, 25% fat)
- **Meal Logging** – Track breakfast, lunch, dinner, and snacks with real-time totals
- **Food Database** – Browse 50+ common foods by category (proteins, carbs, fats, vegetables, fruits, fast food)
- **Search** – Quick lookup by food name
- **Progress Tracking** – Visual progress bars for each macro
- **Collapsible Sections** – Organize logged meals by meal type
- **No Dependencies** – Pure HTML/CSS/JavaScript, works offline

## Usage

1. Download or clone this repository
2. Open `index.html` in your browser
3. Enter your daily targets (calories and macro percentages)
4. Click "Calculate" to set your macro goals
5. Browse the food database or search for specific foods
6. Click foods to log them—adjust quantities with +/− buttons
7. Click "Clear Log" to reset for a new day

## Customization

Edit the `FOODS` array in the HTML (around line 500) to add or modify foods. Each entry needs:

```javascript
{ name: "Food Name", serving: "serving size", cal: 100, pro: 10, carb: 5, fat: 3, fib: 1, cat: "category" }
```

Categories: `proteins`, `carbs`, `fats`, `vegetables`, `fruits`, `fastfood`

## Installation

No installation needed. Just download `index.html` and open it in any modern browser.

For GitHub Pages hosting:
1. Create a repository
2. Upload `index.html`
3. Go to Settings → Pages → set source to main branch
4. Your dashboard will be live at `https://yourusername.github.io/repo-name`

## Browser Support

Works on all modern browsers (Chrome, Firefox, Safari, Edge) and mobile devices.

## License

MIT License – feel free to use, modify, and share.
