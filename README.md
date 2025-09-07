# Website Mirror Tool

A powerful website mirroring tool built with Puppeteer that creates perfect offline copies of websites while preserving all animations, styles, and functionality. Similar to `wget --mirror --convert-links --wait=2` but with enhanced support for modern web technologies.

## Features

- 🕷️ **Complete Website Mirroring** - Recursively crawls and downloads entire websites
- 🎨 **Perfect Design Preservation** - Maintains exact visual appearance including animations
- ⚡ **Animation Support** - Captures CSS animations, JavaScript animations, and media files
- 🔗 **Smart Link Conversion** - Converts all links to work offline
- 📁 **Organized Structure** - Creates clean, navigable directory structure
- ⏱️ **Rate Limiting** - Respectful crawling with configurable delays
- 🛡️ **Error Handling** - Robust error handling and retry mechanisms
- 📊 **Progress Tracking** - Real-time progress indicators and logging

## Installation

```bash
# Clone or download the project
cd website-mirror

# Install dependencies
npm install

# Make CLI globally available (optional)
npm link
```

## Usage

### Basic Usage

```bash
# Mirror a website
node src/index.js https://example.com

# Or if globally installed
website-mirror https://example.com
```

### Advanced Options

```bash
# Custom output directory
node src/index.js https://example.com -o ./my-mirror

# Custom wait time between requests (default: 2 seconds)
node src/index.js https://example.com -w 5

# Limit crawl depth
node src/index.js https://example.com -d 5

# Increase concurrent downloads
node src/index.js https://example.com --concurrent 5

# Custom timeout for page loads
node src/index.js https://example.com --timeout 60

# Custom user agent
node src/index.js https://example.com --user-agent "MyBot/1.0"

# Verbose logging
node src/index.js https://example.com --verbose

# Skip animation-heavy resources (faster but less complete)
node src/index.js https://example.com --no-animations
```

### Complete Example

```bash
node src/index.js https://example.com \
  --output ./mirrored-sites/example \
  --wait 3 \
  --depth 10 \
  --concurrent 3 \
  --timeout 30 \
  --verbose
```

## How It Works

1. **Page Crawling**: Uses Puppeteer to load pages with full JavaScript execution
2. **Resource Interception**: Captures all network requests for comprehensive asset collection
3. **Animation Detection**: Waits for animations and dynamic content to load
4. **Asset Download**: Downloads CSS, JavaScript, images, fonts, and media files
5. **Link Conversion**: Converts all URLs to relative paths for offline usage
6. **Structure Preservation**: Maintains original website structure and hierarchy

## Supported Content Types

- **HTML Pages** - All HTML content with full DOM rendering
- **Stylesheets** - CSS files with @import resolution and url() conversion
- **JavaScript** - All JS files including animation libraries (GSAP, anime.js, etc.)
- **Images** - JPG, PNG, GIF, SVG, WebP, AVIF
- **Fonts** - WOFF, WOFF2, TTF, OTF, EOT
- **Media** - MP4, WebM, OGG, MP3, WAV
- **Other Assets** - JSON, XML, PDF, and more

## Animation Preservation

The tool specifically handles:

- **CSS Animations** - @keyframes, transitions, transforms
- **JavaScript Animations** - GSAP, anime.js, Lottie, and custom animations
- **Media Animations** - GIFs, videos, animated SVGs
- **Dynamic Content** - Content loaded after page initialization

## Directory Structure

```
mirrored-site/
├── index.html              # Main page
├── about/
│   └── index.html          # Subpages
├── assets/
│   ├── example.com/
│   │   ├── css/
│   │   ├── js/
│   │   ├── images/
│   │   └── fonts/
│   └── cdn.example.com/    # External assets organized by domain
└── ...
```

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `--output, -o` | `./mirrored-site` | Output directory |
| `--wait, -w` | `2` | Wait time between requests (seconds) |
| `--depth, -d` | `10` | Maximum crawl depth |
| `--concurrent` | `3` | Concurrent downloads |
| `--timeout` | `30` | Page load timeout (seconds) |
| `--user-agent` | Default Chrome | Custom user agent string |
| `--verbose` | `false` | Enable verbose logging |
| `--no-animations` | `false` | Skip animation-heavy resources |

## Comparison with wget

| Feature | wget | Website Mirror |
|---------|------|----------------|
| Static HTML | ✅ | ✅ |
| CSS/JS Assets | ✅ | ✅ |
| Link Conversion | ✅ | ✅ |
| JavaScript Execution | ❌ | ✅ |
| Animation Preservation | ❌ | ✅ |
| Modern Web Apps | ❌ | ✅ |
| Rate Limiting | ✅ | ✅ |
| Recursive Crawling | ✅ | ✅ |

## Troubleshooting

### Common Issues

1. **Memory Usage**: For large sites, consider reducing `--concurrent` value
2. **Timeout Errors**: Increase `--timeout` for slow-loading pages
3. **Missing Assets**: Enable `--verbose` to see detailed download logs
4. **Rate Limiting**: Increase `--wait` time if getting blocked

### Performance Tips

- Use `--no-animations` for faster mirroring of simple sites
- Adjust `--concurrent` based on your network and target server
- Set appropriate `--depth` to avoid infinite crawling
- Use `--timeout` to handle slow pages gracefully

## License

ISC License

## Contributing

Contributions are welcome! Please feel free to submit issues and pull requests.
