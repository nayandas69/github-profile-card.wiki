# API Reference

## Endpoint

### Get Profile Card

```
GET /card/:username

```

Returns an SVG image of the GitHub profile card.

## Parameters

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `username` | string | Yes | GitHub username |

### Query Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `theme` | string | No | default | Theme name for the card |
| `width` | number | No | 600 | Card width in pixels |
| `height` | number | No | 200 | Card height in pixels |

## Examples

### Basic Request

```
[https://github-profile-card-blue.vercel.app/card/nayandas69](https://github-profile-card-blue.vercel.app/card/nayandas69)

```

### With Theme

```
[https://github-profile-card-blue.vercel.app/card/nayandas69?theme=dracula](https://github-profile-card-blue.vercel.app/card/nayandas69?theme=dracula)

```

### Custom Dimensions

```
[https://github-profile-card-blue.vercel.app/card/nayandas69?theme=dracula&width=800&height=250](https://github-profile-card-blue.vercel.app/card/nayandas69?theme=dracula&width=800&height=250)
```

## Response

### Success (200)

Returns an SVG image with content-type `image/svg+xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 200">
  <!-- Profile Card SVG Content -->
</svg>
```

### Error (400)

Invalid username or theme

```json
{
  "error": "Invalid username"
}
```

### Error (404)

User not found

```json
{
  "error": "GitHub user not found"
}
```

### Error (500)

Server error

```json
{
  "error": "Internal server error"
}
```

## Theme List

### Available Themes (56 Total)

**Default:**

- `default`


**Dark Themes (8):**

- `dark`, `dracula`, `monokai`, `nord`, `github_dark`, `slate`, `midnight`, `highcontrast`


**Light Themes (3):**

- `pearl`, `ice`, `sand`


**Pastel Themes (5):**

- `pastel_peach`, `pastel_mint`, `pastel_lavender`, `pastel_lemon`, `pastel_rose`


**Material Design (6):**

- `mui_blue`, `mui_indigo`, `mui_teal`, `mui_deep_purple`, `mui_orange`, `mui_red`


**VSCode Themes (5):**

- `vscode_dark_plus`, `vscode_light`, `vscode_monokai_pro`, `vscode_night_owl`, `vscode_palenight`


**Brand Themes (6):**

- `twitter`, `discord`, `spotify`, `github_light`, `youtube`, `instagram`


**Neon/Vibrant (6):**

- `radical`, `cyberpunk`, `synthwave`, `oceanic`, `mint`, `royal`


**Natural/Warm (10):**

- `gruvbox`, `merko`, `forest`, `rose`, `sunset`, `lavender`, `ember`, `tokyonight`, `onedark`, `cobalt`


**AMOLED (3):**

- `amoled_blue`, `amoled_green`, `amoled_purple`


**Grayscale (3):**

- `grayscale_light`, `grayscale_mid`, `grayscale_dark`


## Rate Limiting

- No authentication required
- No strict rate limits
- Recommended: Cache results for better performance


## CORS

The endpoint supports CORS, allowing requests from any origin.

## Implementation Examples

### Markdown

```markdown
![GitHub Profile Card](https://github-profile-card-blue.vercel.app/card/USERNAME?theme=dracula)
```

### HTML

```html
<img src="https://github-profile-card-blue.vercel.app/card/USERNAME?theme=dracula" alt="GitHub Profile Card">
```

### JavaScript

```javascript
const username = 'nayandas69';
const theme = 'dracula';
const url = `https://github-profile-card-blue.vercel.app/card/${username}?theme=${theme}`;
const img = new Image();
img.src = url;
document.body.appendChild(img);
```

### React

```javascriptreact
export default function ProfileCard() {
  const username = 'nayandas69';
  const theme = 'dracula';

  return (
    <img
      src={`https://github-profile-card-blue.vercel.app/card/${username}?theme=${theme}`}
      alt="GitHub Profile Card"
    />
  );
}
```

## Limitations

- GitHub API rate limits apply
- Large usernames may be truncated
- Profile data cached for 1 hour


## Support

For issues or questions, visit the [GitHub repository](https://github.com/nayandas69/github-profile-card/issues).
