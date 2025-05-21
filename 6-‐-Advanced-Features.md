# Advanced Features

This page covers the advanced features of the Markdown to PDF Book Generator, helping you create more sophisticated and customized PDF books.

## Custom Act Titles

One of the most powerful features is the ability to define custom titles for each act in your book. This improves navigation and gives readers a better understanding of your book's structure.

### Configuration

In your `metadata.json` file, add an `acts` array with entries for each act:

```json
{
  "acts": [
    {
      "number": 1,
      "title": "The Mysterious Case"
    },
    {
      "number": 2,
      "title": "Conspiracies and Betrayal"
    },
    {
      "number": 3,
      "title": "Rescue and Revelation"
    }
  ]
}
```

### Result

With this configuration, your act titles will be displayed as:

- "1. Act: The Mysterious Case"
- "2. Act: Conspiracies and Betrayal"
- "3. Act: Rescue and Revelation"

These titles will appear:
- On the act title pages
- In the PDF bookmarks/navigation
- In the table of contents

### Benefits

Custom act titles provide several benefits:
- Improved navigation for readers
- Better context for each section
- More professional appearance
- Enhanced structure for complex books

## Typography Enhancements

The generator automatically applies several typographical improvements to make your book look more professional.

### Smart Quotes

Straight quotes are automatically converted to curly quotes:

- `"text"` becomes `"text"`
- `'text'` becomes `'text'`

### Em Dashes

Two consecutive hyphens are converted to proper em dashes:

- `text -- text` becomes `text — text`

### Apostrophes

Apostrophes are also improved:

- `I'm` becomes `I'm`
- `It's` becomes `It's`

## Working with Images

### Act Images

You can include images on your act title pages:

1. Name your images according to the pattern: `Act1.png`, `Act2.png`, etc.
2. Place them in one of these locations:
   - The root directory of your book
   - Inside the respective act directory
   - In a central `images` directory

The generator will automatically size and position these images on the act title pages.

### Large Images

For images larger than 1MB, the generator includes special handling:

1. Images are downloaded using an optimized method that bypasses GitHub API limitations
2. Proper URL encoding ensures images with spaces in filenames work correctly
3. Alternative download methods are attempted if the primary method fails

This allows you to include high-quality images without running into technical limitations.

## PDF Bookmarks

The generator automatically creates a hierarchical bookmark structure in the PDF:

- Book title (top level)
- Acts (second level)
- Chapters (third level)

This makes navigation within PDF readers much easier, especially for longer books.

## Hyphenation

Automatic hyphenation improves text flow and justification. You can control this feature in your `metadata.json`:

```json
{
  "hyphenate": true,
  "language": "en"
}
```

The `language` parameter ensures hyphenation follows the rules of your book's language.

## Custom CSS Styling (Experimental)

> Note: This feature is experimental and may not be fully supported in all cases.

You can apply custom CSS styles to your PDF by including a `styles.css` file in your book's root directory:

```css
/* Example styles.css */
.chapter-title {
  color: #2c3e50;
  border-bottom: 1px solid #ecf0f1;
  padding-bottom: 10px;
}

p {
  text-align: justify;
  line-height: 1.6;
}
```

## GitHub Integration Features

### Private Repositories

The generator supports private GitHub repositories with authentication:

1. Generate a GitHub Personal Access Token with `repo` scope
2. Enter the token in the generator's interface
3. The generator will authenticate and access your private repository

### Branch Selection

You can specify which branch of your repository to use:

```
https://github.com/username/repository/tree/develop
```

This allows you to maintain separate branches for different versions of your book.

## Command Line Interface

For advanced users, the generator includes a command-line interface for automation:

```bash
php generate.php --github=username/repo --token=your_token --output=book.pdf
```

This allows you to integrate the generator into build processes or script automated PDF generation.

## Custom Page Headers/Footers

You can define custom headers and footers in your `metadata.json`:

```json
{
  "header": "My Book - {PAGENO}",
  "footer": "{DATE j-m-Y} - {AUTHOR}"
}
```

Supported variables include:
- `{PAGENO}`: Current page number
- `{TITLE}`: Book title
- `{AUTHOR}`: Book author
- `{DATE format}`: Current date in specified format

## PDF Metadata

The generator embeds metadata in the PDF file for better integration with digital libraries:

- Title
- Author
- Subject/Description
- Keywords
- Creation date
- PDF producer

## Next Steps

Now that you understand the advanced features:

- Check the [[Configuration Reference](https://github.com/Ubivis/bookcreator/wiki/4-%E2%80%90-Configuration-Reference)](Configuration-Reference) for all available options
- Review [[Troubleshooting](https://github.com/Ubivis/bookcreator/wiki/7-%E2%80%90-Troubleshooting)](Troubleshooting) if you encounter any issues
- Read the [[FAQ](https://github.com/Ubivis/bookcreator/wiki/8-%E2%80%90-FAQ)](FAQ) for answers to common questions