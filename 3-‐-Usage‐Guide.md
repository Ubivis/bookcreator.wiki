# Usage Guide

This guide explains how to use the Markdown to PDF Book Generator to create beautiful PDF books from your Markdown content.

## Basic Workflow

The general workflow for using the generator is:

1. Prepare your Markdown content with proper structure
2. Create the metadata configuration file (if needed)
3. Either upload your files locally or publish them to GitHub
4. Use the generator's interface to convert to PDF

## Web Interface

When you open the generator in a web browser, you'll see a simple interface with tabs for different input methods.

### Tab 1: File Upload

Use this tab to upload a single Markdown file from your local computer:

1. Click the "Choose File" button
2. Select your Markdown file (must have `.md` extension)
3. Click "Generate PDF"
4. The system will process your file and provide a download link for the resulting PDF

This method is best for simple documents or for testing.

### Tab 2: GitHub Repository

Use this tab to process content from a GitHub repository:

1. Enter the URL of your GitHub repository (e.g., `https://github.com/username/my-book`)
2. If it's a private repository, enter your GitHub token
3. Choose the processing mode:
   - **Single Markdown File**: Select this if your book is in a single file
   - **Directory Structure**: Select this if your book is organized in acts and chapters
4. If using a single file, enter the path to the file within the repository
5. If using directory structure, enter the root directory of your book
6. Click "Generate PDF"
7. The system will download your content, process it, and provide a download link

This method is recommended for larger books with complex structure.

## Using with GitHub

GitHub integration offers several advantages:

- Version control for your book content
- Collaborative editing
- Structured organization
- Automated PDF generation whenever you update content

### Step 1: Set up Your Repository

1. Create a repository on GitHub
2. Structure your content according to the [[Directory Structure](https://github.com/Ubivis/bookcreator/wiki/5-%E2%80%90-Directory-Structure)](Directory-Structure) guidelines
3. Add your Markdown files and metadata

Example repository structure:
```
MyBook/
├── metadata.json
├── cover.jpg
├── 1. Act/
│   ├── 01. Chapter.md
│   ├── 02. Chapter.md
├── 2. Act/
│   ├── 01. Chapter.md
│   └── ...
```

### Step 2: Generate GitHub Token (for private repositories)

If your repository is private, you'll need a Personal Access Token:

1. Sign in to GitHub
2. Go to Settings → Developer settings → Personal access tokens → Tokens (classic)
3. Click "Generate new token"
4. Enter a name (e.g., "PDF Book Generator")
5. Select the "repo" scope
6. Click "Generate token"
7. Copy the generated token (it will only be shown once!)

### Step 3: Generate PDF

1. Open the generator in your browser
2. Go to the GitHub Repository tab
3. Enter your repository URL
4. Enter your token (if needed)
5. Select the directory structure mode
6. Click "Generate PDF"

### Continuous Integration (Advanced)

For advanced users, you can set up a workflow to automatically generate PDFs whenever you update your repository. This requires:

1. A server running the generator
2. A GitHub webhook pointing to your server
3. A custom script to handle the webhook and run the generator

## Using with Local Files

For local usage, you have two options:

### Option 1: Single Markdown File

1. Create a Markdown file with the proper structure (see below)
2. Open the generator and use the File Upload tab
3. Select your file and generate the PDF

Example structure for a single Markdown file:

```markdown
# My Book Title
**Author:** John Smith

## 1. Act
### Chapter 1: Introduction
Content goes here...

### Chapter 2: Getting Started
More content...

## 2. Act
### Chapter 3: Advanced Topics
Even more content...
```

### Option 2: [Directory Structure](https://github.com/Ubivis/bookcreator/wiki/5-%E2%80%90-Directory-Structure)

1. Create a directory structure following the [Directory Structure](Directory-Structure) guidelines
2. Compress the entire directory as a ZIP file
3. Use the File Upload tab to upload the ZIP (currently only via GitHub method)

## Command Line Usage (Advanced)

For advanced users or for automated processing, you can use the generator from the command line:

```bash
php generate.php --input=/path/to/file.md --output=/path/to/output.pdf
```

Or with GitHub:

```bash
php generate.php --github=username/repository --branch=main --output=/path/to/output.pdf
```

## Tips for Best Results

1. **Consistent Formatting**: Use consistent Markdown formatting throughout your document
2. **Image Sizing**: Keep images at reasonable sizes (under 1MB each) for better performance
3. **Proper Headers**: Use H1 for title, H2 for acts, H3 for chapters
4. **Metadata**: Create a proper metadata.json file to control formatting and appearance
5. **Preview**: Always preview the generated PDF to ensure correct formatting

## Next Steps

- Learn about [[Configuration Options](https://github.com/Ubivis/bookcreator/wiki/4-%E2%80%90-Configuration-Reference)](Configuration-Reference)
- Explore the recommended [[Directory Structure](https://github.com/Ubivis/bookcreator/wiki/5-%E2%80%90-Directory-Structure)](Directory-Structure)
- Discover [[Advanced Features](https://github.com/Ubivis/bookcreator/wiki/6-%E2%80%90-Advanced-Features)](Advanced-Features) like custom act titles