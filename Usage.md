# Usage Guide

## Basic Usage

### Generating Your Profile Card

The simplest way to generate your GitHub Profile Card:

```bash
[https://github-profile-card-blue.vercel.app/card/YOUR_USERNAME](https://github-profile-card-blue.vercel.app/card/YOUR_USERNAME)
```


Replace `YOUR_USERNAME` with your actual GitHub username.

### Adding Themes

To customize your card with a theme, add the `theme` parameter:

```bash
[https://github-profile-card-blue.vercel.app/card/YOUR_USERNAME?theme=THEME_NAME](https://github-profile-card-blue.vercel.app/card/YOUR_USERNAME?theme=THEME_NAME)
```

**Example:**

```
bash
[https://github-profile-card-blue.vercel.app/card/nayandas69?theme=dracula](https://github-profile-card-blue.vercel.app/card/nayandas69?theme=dracula)
```

### Available Themes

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

### Using in Markdown

Add to your GitHub README.md:

```
![My GitHub Profile Card](https://github-profile-card-blue.vercel.app/card/YOUR_USERNAME?theme=dracula)
```

### Using in HTML

```html
<img src="https://github-profile-card-blue.vercel.app/card/YOUR_USERNAME?theme=dracula" alt="GitHub Profile Card">
```

### Responsive Cards

Cards automatically scale to fit different screen sizes. They work perfectly on:

- Desktop browsers
- Tablets
- Mobile devices


### Customization Examples

**Dark Mode:**

```bash
https://github-profile-card-blue.vercel.app/card/nayandas69?theme=github_dark
```

**Light Mode:**

```bash
https://github-profile-card-blue.vercel.app/card/nayandas69?theme=pearl
```

**Brand Themed:**

```bash
https://github-profile-card-blue.vercel.app/card/nayandas69?theme=spotify
```

### SVG Output

All cards are generated as SVG format for:

- Perfect scalability
- Small file size
- Perfect rendering on any device


### Tips & Tricks

1. **Test Themes**: Visit [Home](Home) to preview all themes
2. **Find Your Style**: Browse theme categories to find your perfect match
3. **Share Your Card**: Use GitHub profile cards in your portfolio or personal website
4. **Performance**: SVG format ensures fast loading times


For more technical details, see the [API Reference](API).
