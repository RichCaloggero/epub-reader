# EPUB File Format Research

Research conducted for the epub-reader project, February 2026.

## 1. Internal Structure of an EPUB File

An EPUB file is a **standard ZIP archive** renamed with a `.epub` extension. It follows the Open Container Format (OCF) specification. The internal structure has these required components:

### mimetype (required, must be first file)
- Contains exactly: `application/epub+zip`
- Must be the **first entry** in the ZIP archive
- Must be stored **uncompressed** (no Deflate)
- No byte order mark (BOM) or trailing whitespace allowed
- This allows file-type detection tools to identify EPUB files by reading the first bytes

### META-INF/ directory (required)
- `container.xml` (required) - The bootstrap file that points to the Package Document:
  ```xml
  <?xml version="1.0"?>
  <container version="1.0" xmlns="urn:oasis:names:tc:opendocument:xmlns:container">
    <rootfiles>
      <rootfile full-path="content.opf" media-type="application/oebps-package+xml"/>
    </rootfiles>
  </container>
  ```
- `encryption.xml` (optional) - Encryption metadata
- `manifest.xml` (optional) - Container contents listing
- `metadata.xml` (optional) - Container-level metadata
- `rights.xml` (optional) - DRM/licensing information
- `signatures.xml` (optional) - Digital signatures

### Package Document / content.opf (required)
The central manifest file with three major sections:
- **metadata** - Dublin Core metadata (title, author, language, identifier, publisher, date)
- **manifest** - Complete inventory of every file in the publication (id, href, media-type)
- **spine** - Ordered list of content document references defining the reading sequence

### Content directory (typically OEBPS/ or OPS/, but can be any path)
Contains all publication resources:
- XHTML content documents (the book text)
- CSS stylesheets
- Images (JPEG, PNG, GIF, SVG)
- Fonts (OTF, TTF, WOFF, WOFF2)
- Navigation documents (toc.ncx for EPUB 2, nav.xhtml for EPUB 3)

### ZIP compression rules
- Only uncompressed (stored) or Deflate compression allowed
- No other compression methods (LZMA, bzip2, etc.) are permitted

### Example from our sample file (Secrets of the JavaScript Ninja)
```
mimetype                              (20 bytes, uncompressed)
META-INF/container.xml                (244 bytes)
content.opf                           (28 KB, package document)
toc.ncx                               (8.2 KB, table of contents)
stylesheet.css                        (5.6 KB)
page_styles.css                       (58 bytes)
resig - Copy/kindle_split_001.html    (content chapter)
resig - Copy/kindle_split_002.html    (content chapter)
...                                   (31 HTML files total)
resig - Copy/01fig01.jpg              (figure image)
resig - Copy/01fig02_alt.jpg          (figure image)
...                                   (264 image files total)
```

## 2. Encryption and DRM

### EPUB is NOT inherently encrypted
The ZIP archive itself is unencrypted. DRM protection is **optional** and applied at the publisher/distributor level.

### DRM Methods

**Adobe ADEPT (most common)**
- Per-user RSA key encryption + per-book AES encryption
- The user's RSA private key encrypts the book's AES key
- The AES key encrypts all content (AES-CBC with random IV)
- Used by: Adobe Digital Editions, Google Play Books, Kobo, OverDrive
- Note: This system was cryptographically compromised years ago due to exposed RSA keys

**Apple FairPlay**
- Proprietary to Apple Books
- Device-tied encryption

**Amazon Kindle DRM**
- Proprietary, used for .mobi/.azw/.azw3 formats
- Not directly applicable to .epub files

### Font Obfuscation
- A separate (non-DRM) mechanism to prevent font extraction
- XOR-based obfuscation of the first 1040 bytes of embedded font files
- Uses SHA-1 hash derived from the publication's unique identifier as the key
- Reading systems can automatically deobfuscate; prevents casual font piracy

### Social/Watermark DRM
- Embeds visible or invisible identifiers in content
- Doesn't prevent copying but enables tracking
- Some publishers prefer this over technical DRM

### Our sample file
No encryption. The ZIP is readable with any standard ZIP tool.

## 3. HTML Content Format

### EPUB 2 (our sample file)
- Uses **XHTML 1.1** - XML-serialized HTML
- Strict XML syntax required (all tags closed, attributes quoted, entities escaped)
- Also supported DTBook (an XML format for academic texts)

### EPUB 3 (current standard)
- Uses **HTML5 serialized as XHTML** (XML-strict syntax)
- Full HTML5 element support (article, section, nav, figure, audio, video, etc.)
- File extension: `.xhtml`
- Must parse as valid XML (self-closing tags, proper nesting)

### EPUB-specific extensions
- `epub:type` attribute for semantic enrichment (e.g., `epub:type="chapter"`)
- `epub:switch` for conditional content display
- `epub:trigger` for non-scripted multimedia control
- SSML attributes (`ssml:ph`, `ssml:alphabet`) for text-to-speech

### Content restrictions
- Scripting is optional and disabled by default in most reading systems
- When supported, scripts run in a sandboxed container
- MathML and inline SVG are supported in EPUB 3

### Our sample file's HTML format
```xml
<?xml version='1.0' encoding='utf-8'?>
<html xmlns:mbp="Kindle" xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <title>Secrets of the JavaScript Ninja</title>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8"/>
    <link href="../stylesheet.css" rel="stylesheet" type="text/css"/>
    <link href="../page_styles.css" rel="stylesheet" type="text/css"/>
  </head>
  <body class="calibre">
    <h2 class="part" id="part01">Part 1. Preparing for training</h2>
    <p class="noind">This part of the book will set the stage...</p>
    ...
  </body>
</html>
```

Key observations:
- XHTML namespace declaration on `<html>` element
- Custom Kindle namespace (`xmlns:mbp="Kindle"`) from conversion
- Calibre-generated CSS class names (`.calibre`, `.noind`, `.part`)
- CSS linked via relative paths (`../stylesheet.css`)
- Images referenced with relative paths within the same directory

## 4. Reading Order: Spine, Manifest, and TOC

Three interconnected systems define navigation:

### Manifest
- **Purpose**: Complete file inventory
- **What it contains**: Every single file in the publication mapped by ID
- **Structure**: `<item id="html31" href="resig - Copy/kindle_split_000.html" media-type="application/xhtml+xml"/>`
- **Scope**: XHTML, CSS, images, fonts, NCX, navigation docs - everything

### Spine
- **Purpose**: Defines the **default linear reading order** (what "next page" follows)
- **Structure**: Ordered sequence of `<itemref idref="html31"/>` elements
- **Key point**: References manifest items by ID
- **Optional attribute**: `linear="no"` marks items not part of primary flow
- **The spine order can differ from the TOC order**

### Table of Contents

**EPUB 2 - NCX (Navigation Center eXtended)**:
```xml
<navMap>
  <navPoint class="chapter" playOrder="1">
    <navLabel><text>Copyright</text></navLabel>
    <content src="resig%20-%20Copy/kindle_split_001.html"/>
  </navPoint>
  <navPoint class="chapter" playOrder="8">
    <navLabel><text>Part 1. Preparing for training</text></navLabel>
    <content src="resig%20-%20Copy/kindle_split_008.html"/>
    <!-- Can contain nested navPoints for subsections -->
  </navPoint>
</navMap>
```

**EPUB 3 - Navigation Document (nav.xhtml)**:
- HTML-based navigation using `<nav>` elements
- Human and machine readable
- Can include: table of contents, page lists, landmarks
- Mandatory (NCX was optional in EPUB 2)

### How they relate
```
Manifest = "Here are ALL the files"
Spine    = "Read the HTML files in THIS order" (next/previous page)
TOC      = "Here are the human-friendly chapter labels and links"
```

The TOC and spine may present content in different orders. The spine is authoritative for linear reading progression.

## 5. CSS, Images, and Fonts Packaging

### CSS Stylesheets
- Standard CSS files stored inside the ZIP
- Must be listed in the manifest with `media-type="text/css"`
- Referenced from HTML via `<link rel="stylesheet">` with relative paths
- EPUB spec requires support for a subset of CSS 2.0 (OPS Style Sheets)
- Reading systems may support more CSS features at their discretion

### Images
- Standard web formats: JPEG, PNG, GIF, SVG
- Stored as individual files in the archive
- Referenced via relative paths in `<img src="">` attributes
- Must be listed in the manifest
- Best practice: use relative dimensions (percentages) for responsive reflow

### Fonts
- Embedded as files inside the ZIP archive
- Supported formats: OpenType (.otf, .ttf), WOFF, WOFF2, SFNT
- Must be listed in the manifest
- Referenced via `@font-face` in CSS
- Font obfuscation (XOR of first 1040 bytes) is common to prevent extraction
- Remote fonts (hosted externally) are also allowed

### Remote resources
- Fonts, audio, and video can be hosted remotely (not packaged in the archive)
- Most other resources must be inside the container
- Reduces file size for multimedia publications

### Our sample file
- Two CSS files: `stylesheet.css` (5.6 KB with Calibre-generated class styles) and `page_styles.css` (58 bytes, just page margins)
- 264 JPEG images for figures and diagrams
- No embedded fonts (relies on reader defaults)
- All resources at the ZIP root or in the `resig - Copy/` subdirectory

## 6. EPUB 2 vs EPUB 3 Differences

| Feature | EPUB 2 | EPUB 3 |
|---------|--------|--------|
| **Released** | 2007 | October 2011 (current: 3.3, May 2023) |
| **Governing body** | IDPF | W3C (merged with IDPF in 2017) |
| **Base content format** | XHTML 1.1, DTBook | HTML5 as XHTML |
| **Navigation** | NCX (optional) | Navigation Document (mandatory) |
| **Scripting** | Discouraged | Optional, sandboxed |
| **Audio/Video** | Not supported | Native `<audio>` and `<video>` |
| **Math** | Not supported | MathML |
| **SVG** | Limited | Full support, can be spine items |
| **Layout** | Reflowable only | Reflowable + Fixed Layout |
| **Accessibility** | Basic | Rich metadata, ARIA support |
| **Metadata** | Dublin Core | Dublin Core + extensible `meta` element |
| **Semantic markup** | None | `epub:type` attribute |
| **Text-to-speech** | None | SSML integration |
| **Media overlays** | None | Synchronized audio narration |

### Removed in EPUB 3
- DTBook markup format
- `tours` element
- Out-of-line XML islands
- Filesystem container support
- Old `meta` element syntax (replaced)

### Backward compatibility
- EPUB 2 files are generally readable by EPUB 3 reading systems
- EPUB 3 files typically cannot be read by EPUB 2 readers
- Many EPUB 3 files include a legacy NCX for backward compatibility

## 7. How EPUB Files Are Created

### Typical creation workflow
1. **Prepare manuscript** - structure with semantic headings (H1 for chapters, H2 for sections)
2. **Import into authoring tool** - from Word .docx, PDF, Markdown, HTML
3. **Set metadata** - title, author, language, ISBN/UUID, cover image
4. **Export as EPUB** - tool generates the ZIP with all required metadata files
5. **Validate** - check against EPUB specification using validator tools
6. **Test** - verify across multiple reading systems

### Authoring tools

**Sigil** (Free, Open Source)
- Dedicated WYSIWYG EPUB editor with code view
- Cross-platform (Windows, Mac, Linux)
- Good for both beginners and advanced users

**Calibre** (Free, Open Source)
- E-book management and format conversion tool
- Converts from many formats (MOBI, PDF, DOC, HTML) to EPUB
- Our sample file was created with Calibre 1.36.0
- Generates characteristic CSS class names like `.calibre`, `.calibre1`, etc.

**Adobe InDesign** (Commercial)
- Professional desktop publishing
- Advanced layout control
- Industry standard for professional publications

**Pandoc** (Free, Open Source, CLI)
- Universal document converter
- Converts Markdown, HTML, DOC, LaTeX to EPUB
- Excellent for technical documentation

**Vellum** (Commercial, Mac only)
- Intuitive book design and layout
- Multi-format export

### Our sample file's creation
Created with Calibre 1.36.0, likely converted from a Kindle/MOBI source (evidenced by the `xmlns:mbp="Kindle"` namespace in HTML files and the `kindle_split_NNN.html` naming convention).

## 8. JavaScript Libraries for Browser-Based EPUB Parsing

### epub.js (most popular)
- **GitHub**: github.com/futurepress/epub.js (6.9k stars)
- **License**: BSD
- Parses and renders EPUB 3 files in the browser
- Uses iframes for content isolation and security
- Supports paginated and scrolling display modes
- Has a hook system for customization
- Scripting disabled by default for security
- Depends on JSZip for ZIP handling

### JSZip
- **GitHub**: github.com/Stuk/jszip
- **Purpose**: ZIP file creation/extraction in JavaScript
- Works in both browser and Node.js
- Used by epub.js internally
- We use this directly for our reader since we parse EPUB structure ourselves

### Other libraries
- **epub-parser** (github.com/gaoxiaoliangz/epub-parser) - Lightweight parser
- **node-epub** (github.com/julien-c/epub) - Node.js-based reader
- **@smoores/epub** - Newer alternative

### Why we chose to parse directly instead of using epub.js
For our screen-reader-accessible reader, we need full control over the DOM output:
- epub.js renders content inside iframes, which creates accessibility barriers
- We need to inject ARIA attributes, manage focus, and control the heading hierarchy
- We want to present the entire book as a single navigable page (not paginated)
- Direct parsing with JSZip + DOMParser gives us complete control
- The EPUB structure (especially EPUB 2) is straightforward enough that a custom parser is not overly complex

## Sources

- [EPUB 3.3 Specification (W3C)](https://www.w3.org/TR/epub-33/)
- [EPUB 3.0 Specification (IDPF)](https://idpf.org/epub/30/)
- [EPUB Open Container Format (OCF) 3.0](https://idpf.org/epub/30/spec/epub30-ocf.html)
- [EPUB Content Documents 3.0](https://idpf.org/epub/30/spec/epub30-contentdocs.html)
- [EPUB 3.0 Overview](https://idpf.org/epub/30/spec/epub30-overview.html)
- [EPUB 3 Changes from EPUB 2.0.1](https://idpf.org/epub/30/spec/epub30-changes-20111011.html)
- [Anatomy of an EPUB 3 File (EDRLab)](https://www.edrlab.org/open-standards/anatomy-of-an-epub-3-file/)
- [epub.js GitHub Repository](https://github.com/futurepress/epub.js)
- [epub.js Documentation](http://epubjs.org/documentation/0.3/)
- [DAISY Publishing - Reading Order](https://kb.daisy.org/publishing/docs/epub/reading-order.html)
- [DAISY Publishing - Table of Contents](https://kb.daisy.org/publishing/docs/navigation/toc.html)
