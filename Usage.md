# Usage Guide

## Basic Usage

### Generating Your Profile Card

The simplest way to generate your GitHub Profile Card:

```
https://github-profile-card-blue.vercel.app/card/YOUR_USERNAME
```

Replace `YOUR_USERNAME` with your actual GitHub username.

### Adding Themes

To customize your card with a theme, add the `theme` parameter:

```
https://github-profile-card-blue.vercel.app/card/YOUR_USERNAME?theme=THEME_NAME
```

**Example:**

```
https://github-profile-card-blue.vercel.app/card/nayandas69?theme=dracula
```

---

## Query Parameters

| Parameter      | Default   | Description |
|----------------|-----------|-------------|
| `theme`        | `default` | Theme name (see [Theme List](#available-themes)) |
| `title_color`  | —         | Hex color for the display name (without `#`, e.g. `ff0000`) |
| `text_color`   | —         | Hex color for body text and labels |
| `icon_color`   | —         | Hex color for stat icons |
| `bg_color`     | —         | Hex color for the card background |
| `border_color` | —         | Hex color for the card border |
| `hide_border`  | `false`   | Set to `true` to remove the card border |
| `compact`      | `false`   | Set to `true` to hide bio, pronouns, X/Twitter handle, and language labels |
| `fields`       | (all)     | Comma-separated sections to show: `stats`, `languages` (or `langs`), `all` |

> **Note:** Color values must be valid 6-digit hex codes **without** the `#` prefix. Invalid values return a `400` error.

---

## Available Themes

**56 themes are available:**

- **Default**: default
- **Dark Themes** (8): dark, dracula, monokai, nord, github_dark, slate, midnight, highcontrast
- **Light Themes** (3): pearl, ice, sand
- **Pastel Themes** (5): pastel_peach, pastel_mint, pastel_lavender, pastel_lemon, pastel_rose
- **Material Design** (6): mui_blue, mui_indigo, mui_teal, mui_deep_purple, mui_orange, mui_red
- **VSCode Themes** (5): vscode_dark_plus, vscode_light, vscode_monokai_pro, vscode_night_owl, vscode_palenight
- **Brand Themes** (6): twitter, discord, spotify, github_light, youtube, instagram
- **Neon/Vibrant** (6): radical, cyberpunk, synthwave, oceanic, mint, royal
- **Natural/Warm** (10): gruvbox, merko, forest, rose, sunset, lavender, ember, tokyonight, onedark, cobalt
- **AMOLED** (3): amoled_blue, amoled_green, amoled_purple
- **Grayscale** (3): grayscale_light, grayscale_mid, grayscale_dark

---

## Customization Examples

### Theme Examples

**Dark Mode:**

```
https://github-profile-card-blue.vercel.app/card/nayandas69?theme=github_dark
```

**Light Mode:**

```
https://github-profile-card-blue.vercel.app/card/nayandas69?theme=pearl
```

**Brand Themed:**

```
https://github-profile-card-blue.vercel.app/card/nayandas69?theme=spotify
```

### Hide Border

```
https://github-profile-card-blue.vercel.app/card/nayandas69?theme=tokyonight&hide_border=true
```

![GitHub Profile Card](https://github-profile-card-blue.vercel.app/card/nayandas69?theme=tokyonight&hide_border=true)

### Compact Mode

Hides bio, pronouns, X/Twitter handle, and language labels for a minimal card:

```
https://github-profile-card-blue.vercel.app/card/nayandas69?theme=tokyonight&compact=true
```

![GitHub Profile Card](https://github-profile-card-blue.vercel.app/card/nayandas69?theme=tokyonight&compact=true)

### Custom Colors

Override individual theme colors with hex values:

```
https://github-profile-card-blue.vercel.app/card/nayandas69?theme=dark&title_color=ff6e96&icon_color=bd93f9
```

### Show Only Languages (Hide Stats)

```
https://github-profile-card-blue.vercel.app/card/nayandas69?fields=languages
```

### Show Only Stats (Hide Languages)

```
https://github-profile-card-blue.vercel.app/card/nayandas69?fields=stats
```

---

## Embedding Your Card

### Using in Markdown

Add to your GitHub README.md:

```markdown
![My GitHub Profile Card](https://github-profile-card-blue.vercel.app/card/YOUR_USERNAME?theme=dracula)
```

### Using in your project

### HTML

```html
<img
  src="https://github-profile-card-blue.vercel.app/card/YOUR_USERNAME?theme=dracula"
  alt="GitHub Profile Card"
  width="500"
/>
```

### HTML (Linked to Profile)

```html
<a href="https://github.com/YOUR_USERNAME" target="_blank" rel="noopener noreferrer">
  <img
    src="https://github-profile-card-blue.vercel.app/card/YOUR_USERNAME?theme=dracula"
    alt="GitHub Profile Card"
    width="500"
  />
</a>
```

### Markdown

```markdown
![GitHub Profile Card](https://github-profile-card-blue.vercel.app/card/YOUR_USERNAME?theme=dracula)
```

### JavaScript (Vanilla)

```javascript
const username = "YOUR_USERNAME";
const theme = "dracula";

const img = document.createElement("img");
img.src = `https://github-profile-card-blue.vercel.app/card/${username}?theme=${theme}`;
img.alt = "GitHub Profile Card";
img.width = 500;

document.getElementById("card-container").appendChild(img);
```

### TypeScript

```typescript
const username: string = "YOUR_USERNAME";
const theme: string = "dracula";

const img: HTMLImageElement = document.createElement("img");
img.src = `https://github-profile-card-blue.vercel.app/card/${username}?theme=${theme}`;
img.alt = "GitHub Profile Card";
img.width = 500;

const container: HTMLElement | null = document.getElementById("card-container");
if (container) {
  container.appendChild(img);
}
```

### React / Next.js

```javascriptreact
export default function ProfileCard() {
  const username = "YOUR_USERNAME";
  const theme = "dracula";

  return (
    <img
      src={`https://github-profile-card-blue.vercel.app/card/${username}?theme=${theme}`}
      alt="GitHub Profile Card"
      width={500}
    />
  );
}
```

### React (TypeScript)

```typescriptreact
interface ProfileCardProps {
  username: string;
  theme?: string;
}

export default function ProfileCard({ username, theme = "dracula" }: ProfileCardProps) {
  return (
    <img
      src={`https://github-profile-card-blue.vercel.app/card/${username}?theme=${theme}`}
      alt="GitHub Profile Card"
      width={500}
    />
  );
}
```

### Vue.js

```vue
<template>
  <img
    :src="`https://github-profile-card-blue.vercel.app/card/${username}?theme=${theme}`"
    alt="GitHub Profile Card"
    width="500"
  />
</template>

<script setup lang="ts">
const username = "YOUR_USERNAME";
const theme = "dracula";
</script>
```

### Svelte

```svelte
<script>
  let username = "YOUR_USERNAME";
  let theme = "dracula";
</script>

<img
  src="https://github-profile-card-blue.vercel.app/card/{username}?theme={theme}"
  alt="GitHub Profile Card"
  width="500"
/>
```

### Vite + Vanilla JS (`index.html`)

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>GitHub Profile Card</title>
  </head>
  <body>
    <div id="app"></div>
    <script type="module">
      const username = "YOUR_USERNAME";
      const theme = "dracula";
      const app = document.getElementById("app");
      app.innerHTML = `
        <img
          src="https://github-profile-card-blue.vercel.app/card/${username}?theme=${theme}"
          alt="GitHub Profile Card"
          width="500"
        />
      `;
    </script>
  </body>
</html>
```

### Astro

```astro
---
const username = "YOUR_USERNAME";
const theme = "dracula";
---

<img
  src={`https://github-profile-card-blue.vercel.app/card/${username}?theme=${theme}`}
  alt="GitHub Profile Card"
  width="500"
/>
```

### Angular

```typescript
// profile-card.component.ts
import { Component } from "@angular/core";

@Component({
  selector: "app-profile-card",
  standalone: true,
  template: `
    <img
      [src]="cardUrl"
      alt="GitHub Profile Card"
      width="500"
    />
  `,
})
export class ProfileCardComponent {
  username = "YOUR_USERNAME";
  theme = "dracula";
  cardUrl = `https://github-profile-card-blue.vercel.app/card/${this.username}?theme=${this.theme}`;
}
```

### PHP

```php
<?php
  $username = "YOUR_USERNAME";
  $theme = "dracula";
?>

<img
  src="https://github-profile-card-blue.vercel.app/card/<?= htmlspecialchars($username) ?>?theme=<?= htmlspecialchars($theme) ?>"
  alt="GitHub Profile Card"
  width="500"
/>
```

---

## SVG Output

All cards are generated as SVG format for:

- Perfect scalability at any zoom level
- Small file size
- Crisp rendering on any device (including Retina displays)

The card width is fixed at **500px** and the height is **dynamically calculated** based on which sections are visible (bio, stats, languages, etc.).

---

## Tips & Tricks

1. **Test Themes**: Visit [Home](Home) to preview all themes
2. **Compact for READMEs**: Use `compact=true` for a smaller card that fits neatly in profile READMEs
3. **Custom Branding**: Mix any theme with custom color overrides to match your personal brand
4. **Show What Matters**: Use the `fields` param to display only stats or only languages
5. **Clean Look**: Use `hide_border=true` for a borderless card that blends into any background
6. **Performance**: SVG format ensures fast loading and caching keeps response times low

For more technical details, see the [API Reference](API).
