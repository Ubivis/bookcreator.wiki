<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Configuration Reference</h1>
<p>The Markdown to PDF Book Generator offers extensive configuration options through a <code>metadata.json</code> file. This page documents all available settings and their effects.</p>
<h2>Basic Configuration</h2>
<p>Place a <code>metadata.json</code> file in the root directory of your book. This file controls various aspects of the PDF output, from basic metadata to detailed formatting options.</p>
<h3>Minimal Example</h3>
<p>Here's a minimal configuration example:</p>
<pre><code class="language-json">{
  "title": "My Book",
  "author": "John Smith"
}
</code></pre>
<h3>Complete Example</h3>
<p>Here's a comprehensive configuration with all available options:</p>
<pre><code class="language-json">{
  "title": "My Book",
  "author": "John Smith",
  "language": "en",
  "description": "An exciting story about adventure and discovery",
  "publisher": "Self-Published",
  "date": "2025-05-21",
  "cover_image": "cover.jpg",
  
  "format": "A5",
  "font": "DejaVuSerif",
  "font_size": 12,
  "margin_left": 20,
  "margin_right": 20,
  "margin_top": 25,
  "margin_bottom": 25,
  "hyphenate": true,
  
  "acts": [
    {
      "number": 1,
      "title": "The Beginning"
    },
    {
      "number": 2,
      "title": "The Turning Point"
    },
    {
      "number": 3,
      "title": "The Finale"
    }
  ]
}
</code></pre>
<h2>Configuration Parameters</h2>
<h3>Document Metadata</h3>

Parameter | Type | Default | Description
-- | -- | -- | --
title | String | Directory name | The title of the book
author | String | Empty | The author's name
language | String | "en" | Language code (e.g., "en", "de", "fr")
description | String | Empty | Short description of the book
publisher | String | Empty | Publisher's name
date | String | Current date | Publication date (YYYY-MM-DD format)
cover_image | String | Empty | Path to cover image file (relative to root)


<p>You can also specify custom dimensions using an array:</p>
<pre><code class="language-json">"format": [210, 297]
</code></pre>
<p>This creates a page with 210mm width and 297mm height.</p>
<h2>Language Support</h2>
<p>The <code>language</code> parameter affects hyphenation and some typographical features. Supported languages include:</p>
<ul>
<li><code>en</code> - English</li>
<li><code>de</code> - German</li>
<li><code>fr</code> - French</li>
<li><code>es</code> - Spanish</li>
<li><code>it</code> - Italian</li>
<li><code>nl</code> - Dutch</li>
<li><code>ru</code> - Russian</li>
<li><code>pl</code> - Polish</li>
<li><code>cs</code> - Czech</li>
<li><code>hu</code> - Hungarian</li>
<li><code>pt</code> - Portuguese</li>
</ul>
<h2>Advanced Features</h2>
<h3>Typographical Improvements</h3>
<p>The generator automatically applies several typographical improvements:</p>
<ul>
<li>Smart quotes ("text" becomes "text")</li>
<li>Em dashes (-- becomes —)</li>
<li>Improved apostrophes (' becomes ')</li>
</ul>
<p>This behavior is enabled by default and cannot be turned off.</p>
<h3>Image Handling</h3>
<p>Images in Markdown are automatically included in the PDF. The generator handles:</p>
<ul>
<li>Resizing large images to fit page dimensions</li>
<li>Maintaining proper aspect ratios</li>
<li>Supporting PNG, JPG, and GIF formats</li>
</ul>
<p>Images should be referenced with relative paths in your Markdown files:</p>
<pre><code class="language-markdown">![Image description](images/my-picture.jpg)
</code></pre>
<h2>Validating Configuration</h2>
<p>To validate your <code>metadata.json</code> file, you can use online tools like JSONLint (https://jsonlint.com/) to ensure it has the correct format before using it with the generator.</p>
<h2>Next Steps</h2>
<ul>
<li>Review the recommended <a href="https://github.com/Ubivis/bookcreator/wiki/5-%E2%80%90-Directory-Structure">Directory Structure</a></li>
<li>Explore <a href="https://github.com/Ubivis/bookcreator/wiki/6-%E2%80%90-Advanced-Features">Advanced Features</a></li>
<li>Check <a href="https://github.com/Ubivis/bookcreator/wiki/7-%E2%80%90-Troubleshooting">Troubleshooting</a> if you encounter any issues</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Configuration Reference

The Markdown to PDF Book Generator offers extensive configuration options through a `metadata.json` file. This page documents all available settings and their effects.

## Basic Configuration

Place a `metadata.json` file in the root directory of your book. This file controls various aspects of the PDF output, from basic metadata to detailed formatting options.

### Minimal Example

Here's a minimal configuration example:

```json
{
  "title": "My Book",
  "author": "John Smith"
}
```

### Complete Example

Here's a comprehensive configuration with all available options:

```json
{
  "title": "My Book",
  "author": "John Smith",
  "language": "en",
  "description": "An exciting story about adventure and discovery",
  "publisher": "Self-Published",
  "date": "2025-05-21",
  "cover_image": "cover.jpg",
  
  "format": "A5",
  "font": "DejaVuSerif",
  "font_size": 12,
  "margin_left": 20,
  "margin_right": 20,
  "margin_top": 25,
  "margin_bottom": 25,
  "hyphenate": true,
  
  "acts": [
    {
      "number": 1,
      "title": "The Beginning"
    },
    {
      "number": 2,
      "title": "The Turning Point"
    },
    {
      "number": 3,
      "title": "The Finale"
    }
  ]
}
```

## Configuration Parameters

### Document Metadata

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `title` | String | Directory name | The title of the book |
| `author` | String | Empty | The author's name |
| `language` | String | "en" | Language code (e.g., "en", "de", "fr") |
| `description` | String | Empty | Short description of the book |
| `publisher` | String | Empty | Publisher's name |
| `date` | String | Current date | Publication date (YYYY-MM-DD format) |
| `cover_image` | String | Empty | Path to cover image file (relative to root) |

### Page Layout

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `format` | String | "A4" | Page format (A4, A5, Letter, etc.) |
| `margin_left` | Number | 20 | Left margin in mm |
| `margin_right` | Number | 20 | Right margin in mm |
| `margin_top` | Number | 20 | Top margin in mm |
| `margin_bottom` | Number | 20 | Bottom margin in mm |
| `margin_header` | Number | 5 | Header margin in mm |
| `margin_footer` | Number | 5 | Footer margin in mm |

### Typography

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `font` | String | "DejaVuSerif" | Main font family |
| `font_size` | Number | 11 | Base font size in points |
| `hyphenate` | Boolean | true | Enable automatic hyphenation |

### Book Structure

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `auto_toc` | Boolean | true | Generate automatic table of contents |
| `acts` | Array | [ ] | Custom act definitions (see below) |

## Act Configuration

The `acts` array allows you to define custom titles for each act in your book. Each entry should have a `number` (which corresponds to the act number in your directory structure) and a `title` (the descriptive title for that act).

```json
"acts": [
  {
    "number": 1,
    "title": "The Mysterious Case"
  },
  {
    "number": 2,
    "title": "Conspiracies and Betrayal"
  }
]
```

With this configuration, the acts will be displayed in the PDF as:
- "1. Act: The Mysterious Case"
- "2. Act: Conspiracies and Betrayal"

This improves navigation and gives readers a better overview of your book's structure.

## Available Fonts

The generator includes the following fonts by default:

| Font Name | Type | Good For |
|-----------|------|----------|
| DejaVuSerif | Serif | Body text, classic books |
| DejaVuSans | Sans-serif | Modern books, technical content |
| DejaVuSansMono | Monospace | Code examples, technical books |
| DejaVuSerifCondensed | Serif | Compact text, space-saving |
| DejaVuSansCondensed | Sans-serif | Compact headers, space-saving |

## Page Formats

The generator supports the following page formats:

| Format | Dimensions (mm) | Description |
|--------|----------------|-------------|
| A4 | 210 × 297 | Standard European paper size |
| A5 | 148 × 210 | Common book size |
| A6 | 105 × 148 | Small pocket book |
| Letter | 215.9 × 279.4 | US standard paper size |
| Legal | 215.9 × 355.6 | US legal paper size |
| B5 | 176 × 250 | ISO B5 paper size |

You can also specify custom dimensions using an array:

```json
"format": [210, 297]
```

This creates a page with 210mm width and 297mm height.

## Language Support

The `language` parameter affects hyphenation and some typographical features. Supported languages include:

- `en` - English
- `de` - German
- `fr` - French
- `es` - Spanish
- `it` - Italian
- `nl` - Dutch
- `ru` - Russian
- `pl` - Polish
- `cs` - Czech
- `hu` - Hungarian
- `pt` - Portuguese

## Advanced Features

### Typographical Improvements

The generator automatically applies several typographical improvements:

- Smart quotes ("text" becomes "text")
- Em dashes (-- becomes —)
- Improved apostrophes (' becomes ')

This behavior is enabled by default and cannot be turned off.

### Image Handling

Images in Markdown are automatically included in the PDF. The generator handles:

- Resizing large images to fit page dimensions
- Maintaining proper aspect ratios
- Supporting PNG, JPG, and GIF formats

Images should be referenced with relative paths in your Markdown files:

```markdown
![Image description](images/my-picture.jpg)
```

## Validating Configuration

To validate your `metadata.json` file, you can use online tools like JSONLint (https://jsonlint.com/) to ensure it has the correct format before using it with the generator.

## Next Steps

- Review the recommended [[Directory Structure](https://github.com/Ubivis/bookcreator/wiki/5-%E2%80%90-Directory-Structure)](Directory-Structure)
- Explore [[Advanced Features](https://github.com/Ubivis/bookcreator/wiki/6-%E2%80%90-Advanced-Features)](Advanced-Features)
- Check [[Troubleshooting](https://github.com/Ubivis/bookcreator/wiki/7-%E2%80%90-Troubleshooting)](Troubleshooting) if you encounter any issues