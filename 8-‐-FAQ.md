# Frequently Asked Questions

This page answers common questions about the Markdown to PDF Book Generator.

## General Questions

### What is the Markdown to PDF Book Generator?

The Markdown to PDF Book Generator is a PHP-based tool that converts Markdown files into professionally formatted PDF books. It supports structured organization with acts and chapters, custom styling, image integration, and automatic table of contents generation.

### What are the main benefits of using this generator?

- Convert Markdown to PDF without complex tools
- Organize content in a structured manner (acts and chapters)
- Apply professional formatting automatically
- Integrate with GitHub for version control
- Customize appearance through simple JSON configuration
- Use custom act titles for better navigation
- Generate table of contents and bookmarks automatically

### What license is the generator released under?

The generator is released under the MIT License, which allows for both personal and commercial use with minimal restrictions.

## Technical Requirements

### What are the system requirements?

- PHP 7.4 or higher
- Composer
- Web server with PHP support (Apache, Nginx, etc.)
- Minimum 128MB of PHP memory
- Write permissions for the output directory

### Which PHP extensions are required?

- mbstring (for handling UTF-8 text)
- gd or imagick (for image processing)
- curl (for GitHub integration)
- json (for configuration processing)

### Can I run it on shared hosting?

Yes, the generator can run on most shared hosting environments as long as they meet the PHP version requirement and have the necessary extensions enabled.

## Using The Generator

### How do I structure my book files?

The recommended structure is:

```
MyBook/
├── metadata.json
├── 1. Act/
│   ├── 01. Chapter.md
│   ├── 02. Chapter.md
│   └── ...
├── 2. Act/
    ├── 01. Chapter.md
    └── ...
```

See the [[Directory Structure](https://github.com/Ubivis/bookcreator/wiki/5-%E2%80%90-Directory-Structure)](Directory-Structure) page for complete details.

### How do I add images to my book?

Images can be added using standard Markdown syntax:

```markdown
![Image description](images/my-image.jpg)
```

Store your images in an `images` directory within each act directory for best organization.

### How do I create custom act titles?

Add an `acts` array to your `metadata.json` file:

```json
{
  "acts": [
    {
      "number": 1,
      "title": "The Beginning"
    },
    {
      "number": 2,
      "title": "The Middle"
    },
    {
      "number": 3,
      "title": "The End"
    }
  ]
}
```

### What file formats are supported for images?

The generator supports these image formats:
- PNG (.png)
- JPEG (.jpg, .jpeg)
- GIF (.gif)

### How large can my book be?

The generator can handle books of substantial size, but there are practical limits:
- For very large books (500+ pages), consider splitting into volumes
- Individual images should ideally be under 1MB each
- The total book size may be limited by your PHP memory settings

## GitHub Integration

### How do I connect to a private GitHub repository?

1. Generate a Personal Access Token on GitHub with `repo` scope
2. Enter this token in the generator's GitHub tab
3. The generator will use this token to authenticate with GitHub

### Can I use branches other than main/master?

Yes, you can specify a branch when providing the GitHub repository URL:

```
https://github.com/username/repository/tree/develop
```

### Are there rate limits when using GitHub?

Yes, GitHub API has rate limits:
- 60 requests per hour for unauthenticated requests
- 5,000 requests per hour for authenticated requests (with token)

For books with many files, authentication is strongly recommended.

## PDF Features

### What page sizes are supported?

The generator supports standard page sizes including:
- A4 (210 × 297 mm)
- A5 (148 × 210 mm)
- Letter (8.5 × 11 inches)
- Custom dimensions

Set this in your `metadata.json`:
```json
{
  "format": "A5"
}
```

### Can I customize the PDF appearance?

Yes, you can customize:
- Page size and margins
- Font and font size
- Hyphenation
- Act titles
- Cover image

All these are configurable through the `metadata.json` file.

### Does the generator create a table of contents?

Yes, the generator automatically creates a table of contents based on your book structure, including:
- Acts
- Chapters
- PDF bookmarks for navigation

### What fonts are available?

The generator includes these fonts by default:
- DejaVuSerif (default)
- DejaVuSans
- DejaVuSansMono
- DejaVuSerifCondensed
- DejaVuSansCondensed

### Can I use my own fonts?

Custom font support is currently limited. You can only use the built-in fonts listed above.

## [Troubleshooting](https://github.com/Ubivis/bookcreator/wiki/7-%E2%80%90-Troubleshooting)

### Why are my images not displaying?

Common reasons include:
- Incorrect relative paths
- Images larger than 1MB (GitHub API limitation)
- Spaces in image filenames (fixed in latest version)
- Unsupported image formats

See the [Troubleshooting](Troubleshooting) page for detailed solutions.

### Why is my PDF generation failing?

Check these common issues:
- PHP memory limit too low
- Execution timeout
- Invalid Markdown syntax
- Missing or incorrect file paths
- JSON syntax errors in metadata

### How do I increase the memory limit for large books?

In your `.htaccess` file (Apache) or `php.ini`:
```
memory_limit = 256M
max_execution_time = 300
```

### Where are the debug logs located?

Debug logs are created in the `output` directory:
- `output/debug_log.txt`: General operation log
- `output/debug_structure.txt`: Book structure information
- `output/download_debug.txt`: GitHub download information

## Advanced Usage

### Can I use the generator programmatically?

Yes, you can use the generator from the command line or integrate it into your own PHP code:

```php
$generator = new BookGenerator();
$generator->loadFromGitHubDirectory('username', 'repository');
$generator->generatePdf('output.pdf');
```

### Does the generator support multiple languages?

Yes, the generator supports multiple languages for content and hyphenation. Set the language in your `metadata.json`:

```json
{
  "language": "de"
}
```

Supported languages include English, German, French, Spanish, Italian, and more.

### Can I use Markdown extensions?

The generator uses the Parsedown library, which supports standard Markdown syntax. Some extended syntax features may work, but aren't officially supported.

### Can I automate PDF generation with GitHub Actions?

Yes, you can set up a GitHub Action workflow to automatically generate PDFs when you update your repository. This requires:
1. Setting up a server with the generator
2. Creating a webhook endpoint
3. Configuring a GitHub workflow

## Getting Support

### How do I report bugs?

Report bugs through the GitHub repository's issue tracker, including:
- Detailed description of the issue
- Steps to reproduce
- Debug logs
- Information about your environment

### Where can I request new features?

Feature requests can be submitted through the GitHub repository's issue tracker. Describe the feature you'd like and why it would be useful.

### Is commercial support available?

The generator is open source and provided as-is. Check the GitHub repository for contact information if you need commercial support or custom development.