# Troubleshooting

This page provides solutions for common issues you might encounter when using the Markdown to PDF Book Generator.

## General Troubleshooting Steps

Before diving into specific issues, try these general troubleshooting steps:

1. **Check the Debug Log**: Look at `output/debug_log.txt` for detailed error information
2. **Verify PHP Version**: Ensure you're using PHP 7.4 or higher
3. **Check File Permissions**: The `output` directory needs write permissions
4. **Validate Your JSON**: Use a JSON validator on your `metadata.json` file
5. **Update Dependencies**: Run `composer update` to get the latest dependencies

## Common Issues

### PDF Generation Fails

**Symptoms**: The generator starts but fails to produce a PDF, or produces an empty PDF.

**Possible Causes and Solutions**:

1. **Memory Limit**
   - **Cause**: PHP memory limit is too low for your book size
   - **Solution**: Increase memory limit in php.ini or .htaccess:
     ```
     memory_limit = 256M
     ```

2. **Execution Timeout**
   - **Cause**: Script runs longer than the allowed max_execution_time
   - **Solution**: Increase timeout in php.ini:
     ```
     max_execution_time = 300
     ```

3. **Invalid Markdown**
   - **Cause**: Your Markdown contains syntax errors
   - **Solution**: Validate your Markdown with an online tool and fix any issues

4. **File Path Issues**
   - **Cause**: The generator cannot find necessary files
   - **Solution**: Check path references in your Markdown and metadata.json

### Images Not Displaying

**Symptoms**: Images are missing or display as broken links in the PDF.

**Possible Causes and Solutions**:

1. **Incorrect Image Paths**
   - **Cause**: Relative paths in Markdown don't match your directory structure
   - **Solution**: Update image paths to be relative to their chapter file:
     ```markdown
     ![Image description](images/image.jpg)  # Correct
     ![Image description](/images/image.jpg) # May cause issues
     ```

2. **Large Image Files**
   - **Cause**: Images larger than 1MB might fail to download from GitHub
   - **Solution**: 
     - Optimize/resize your images
     - Check the debug log for download errors
     - If the issue persists, update to the latest version which includes improved large file handling

3. **Unsupported Image Format**
   - **Cause**: Using an unsupported image format
   - **Solution**: Use JPG, PNG, or GIF formats only

4. **Spaces in Image Filenames**
   - **Cause**: Image filenames contain spaces
   - **Solution**: 
     - Latest version handles spaces correctly
     - For older versions, rename files to use hyphens instead of spaces
     - Example: `my-image.jpg` instead of `my image.jpg`

### GitHub Integration Problems

**Symptoms**: Cannot access GitHub repository or repository content.

**Possible Causes and Solutions**:

1. **Invalid Token**
   - **Cause**: The GitHub token is invalid or expired
   - **Solution**: Generate a new token with the correct scopes (repo access)

2. **Rate Limiting**
   - **Cause**: GitHub API rate limits exceeded
   - **Solution**: 
     - Authenticate with a token (increases rate limits)
     - Wait and try again later

3. **Repository Not Found**
   - **Cause**: The repository URL is incorrect or the repository is private
   - **Solution**: 
     - Double-check the URL
     - Ensure you have access to the repository
     - Provide a valid token for private repositories

4. **Network Issues**
   - **Cause**: The server cannot connect to GitHub
   - **Solution**: Check server internet connectivity and firewall settings

### Custom Act Titles Not Showing

**Symptoms**: Custom act titles defined in the metadata.json are not displaying correctly.

**Possible Causes and Solutions**:

1. **JSON Format Error**
   - **Cause**: The `acts` array in metadata.json has incorrect format
   - **Solution**: Verify your JSON follows this exact format:
     ```json
     {
       "acts": [
         {
           "number": 1,
           "title": "Title Here"
         }
       ]
     }
     ```

2. **Act Number Mismatch**
   - **Cause**: The act numbers in metadata don't match your directory structure
   - **Solution**: Make sure the `number` values match the numbers in your directory names

3. **Outdated Version**
   - **Cause**: You're using an older version that doesn't support custom act titles
   - **Solution**: Update to the latest version of the generator

### Typographical Issues

**Symptoms**: Text formatting looks incorrect or inconsistent.

**Possible Causes and Solutions**:

1. **Font Issues**
   - **Cause**: Specified font is not available
   - **Solution**: Use one of the built-in fonts in metadata.json:
     ```json
     {
       "font": "DejaVuSerif"
     }
     ```

2. **Character Encoding**
   - **Cause**: Non-UTF-8 characters in your Markdown
   - **Solution**: Save your Markdown files with UTF-8 encoding

3. **Inconsistent Markdown**
   - **Cause**: Mixing different Markdown styles or syntaxes
   - **Solution**: Standardize your Markdown formatting across all files

### Wrong Directory Structure

**Symptoms**: The PDF structure doesn't match your intended book organization.

**Possible Causes and Solutions**:

1. **Incorrect Directory Naming**
   - **Cause**: Your act/chapter naming doesn't follow the expected pattern
   - **Solution**: Ensure act directories are named "N. Act" and chapters "NN. Chapter.md"

2. **Invalid Markdown Headers**
   - **Cause**: Markdown headers don't follow the expected hierarchy
   - **Solution**: Use the correct header levels (H1 for title, H2 for acts, H3 for chapters)

### Debug Logs

If you're still experiencing issues, check the following debug logs:

- `output/debug_log.txt`: General operation log
- `output/debug_structure.txt`: Book structure detection results
- `output/debug_markdown.md`: Combined Markdown content
- `output/download_debug.txt`: GitHub download operations
- `output/act_titles_debug.txt`: Custom act title processing

## Server-Specific Issues

### Plesk

1. **Permission Issues**
   - **Cause**: File permissions too restrictive
   - **Solution**: Set correct permissions:
     ```bash
     chmod 755 -R /var/www/vhosts/example.com/book.example.com
     chmod 777 -R /var/www/vhosts/example.com/book.example.com/output
     ```

2. **PHP Settings**
   - **Cause**: Default PHP settings too restrictive
   - **Solution**: Update settings in Plesk PHP Settings or custom php.ini

### Shared Hosting

1. **Resource Limitations**
   - **Cause**: Shared hosting environment with limited resources
   - **Solution**: 
     - Process smaller books
     - Optimize images before uploading
     - Split large books into multiple smaller ones

2. **PHP Extensions**
   - **Cause**: Required PHP extensions not enabled
   - **Solution**: Request your hosting provider to enable:
     - mbstring
     - gd or imagick
     - curl

## Getting Help

If you've tried everything and still can't resolve the issue:

1. **Check the Wiki**: Make sure you've read all relevant documentation
2. **GitHub Issues**: Check existing issues or create a new one:
   ```
   https://github.com/username/markdown-pdf-book-generator/issues
   ```
3. **Include Details**: When reporting issues, include:
   - Debug logs
   - PHP version
   - Server environment
   - Steps to reproduce the problem

## Next Steps

- Review the [[Configuration Reference](https://github.com/Ubivis/bookcreator/wiki/4-%E2%80%90-Configuration-Reference)](Configuration-Reference) to ensure your settings are correct
- Check the [[FAQ](https://github.com/Ubivis/bookcreator/wiki/8-%E2%80%90-FAQ)](FAQ) for answers to common questions