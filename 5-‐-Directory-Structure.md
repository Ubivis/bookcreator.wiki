# Directory Structure

This page explains the recommended directory structure for organizing your book content for optimal results with the Markdown to PDF Book Generator.

## Overview

The generator works best with a structured approach to organizing your book files. This structure makes it easy to navigate, edit, and maintain your book content while ensuring the generator can correctly process everything.

## Recommended Structure

Here's the recommended directory structure for a book:

```
MyBook/
├── metadata.json         # Book metadata and configuration
├── cover.jpg             # Cover image (optional)
├── Act1.png              # Act images (optional)
├── Act2.png
├── Act3.png
├── 1. Act/               # First act directory
│   ├── 01. Chapter.md    # First chapter
│   ├── 02. Chapter.md    # Second chapter
│   ├── 03. Chapter.md    # Third chapter
│   └── images/           # Images for this act's chapters
│       ├── diagram1.png
│       └── scene1.jpg
├── 2. Act/               # Second act directory
│   ├── 01. Chapter.md
│   ├── 02. Chapter.md
│   └── images/
│       └── chart1.png
└── 3. Act/               # Third act directory
    ├── 01. Chapter.md
    └── 02. Chapter.md
```

## Explanation of Structure Elements

### Root Directory

The root directory contains:

- **metadata.json**: Configuration file for book settings
- **cover.jpg**: Cover image for the book (optional)
- **ActN.png**: Images for each act's title page (optional)
- **Act directories**: One subdirectory per act

### Act Directories

Act directories should follow this naming convention:

```
N. Act
```

Where `N` is the act number. For example:

- `1. Act`
- `2. Act`
- `3. Act`

> **Note**: The spaces in directory names are important. The generator uses these naming conventions to determine the structure of your book.

### Chapter Files

Chapter files should be named with a numbered prefix:

```
NN. Chapter-Name.md
```

Where `NN` is a two-digit chapter number. For example:

- `01. Introduction.md`
- `02. Getting Started.md`
- `10. Conclusion.md`

The two-digit numbers ensure chapters are ordered correctly. The chapter name part can contain spaces and other characters.

### Image Directories

Each act can have an `images` subdirectory for storing images used in that act's chapters. This helps organize your image files logically.

## Alternative Structures

While the above structure is recommended, the generator can accommodate some variations:

### Flat Structure for Acts

If you prefer, you can place act images in the act directories:

```
MyBook/
├── metadata.json
├── 1. Act/
│   ├── Act1.png           # Act image in act directory
│   ├── 01. Chapter.md
│   └── 02. Chapter.md
├── 2. Act/
    ├── Act2.png
    ├── 01. Chapter.md
    └── 02. Chapter.md
```

### Simple Structure

For very simple books, you can use a flat structure with less hierarchy:

```
MyBook/
├── metadata.json
├── 01. Chapter.md
├── 02. Chapter.md
├── 03. Chapter.md
└── images/
    └── diagram1.png
```

In this case, all chapters will be treated as part of a single act.

## Markdown File Structure

Each chapter Markdown file should be structured as follows:

```markdown
This is the content of the chapter. You don't need to include a heading 
for the chapter itself, as the generator will use the filename.

## First Section

Content of the first section...

### Subsection

Content of a subsection...

## Second Section

More content...

![Image description](images/myimage.jpg)
```

Notice that you don't need to include a chapter title as a heading, as the generator will use the filename to create the chapter title in the PDF.

## Guidelines for File Naming

To ensure the generator properly processes your files, follow these naming guidelines:

1. **Use consistent numbering**: Keep your numbering scheme consistent (01, 02, 03, etc.)
2. **Avoid special characters**: Stick to letters, numbers, spaces, hyphens, and underscores in filenames
3. **Use descriptive names**: Choose clear, descriptive names for your chapters
4. **Maintain sequence**: Number your files sequentially to preserve the intended reading order
5. **Be mindful of case**: Some servers are case-sensitive, so be consistent with capitalization

## GitHub Repositories

When using GitHub to host your book content, you can create a repository with this exact structure. The generator will navigate the repository and find all your files automatically.

## Next Steps

Now that you understand the directory structure:

- Learn about [[Configuration Options](https://github.com/Ubivis/bookcreator/wiki/3-%E2%80%90-Configuration-Reference)](Configuration-Reference)
- Explore [[Advanced Features](https://github.com/Ubivis/bookcreator/wiki/6-%E2%80%90-Advanced-Features)](Advanced-Features)
- Check [[Troubleshooting](https://github.com/Ubivis/bookcreator/wiki/8-%E2%80%90-FAQ)](Troubleshooting) if you encounter any issues