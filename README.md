<img src="icon.png" width="128" height="128" alt="p5.js Project Generator icon">

# p5.js 2.x Project Generator

[![VS Code Marketplace](https://vsmarketplacebadges.dev/version/Irti.p5js-project-generator.svg?label=VS%20Code&style=flat-square&logo=visualstudiocode)](https://marketplace.visualstudio.com/items?itemName=Irti.p5js-project-generator) [![Open VSX](https://img.shields.io/open-vsx/v/Irti/p5js-project-generator.svg?label=Open%20VSX&style=flat-square)](https://open-vsx.org/extension/Irti/p5js-project-generator)

A Visual Studio Code extension that quickly generates new [p5.js 2.0](https://p5js.org/) projects with a clean, minimal setup. Perfect for artists, designers, educators, and anyone getting started with creative coding.

## Features

- **Quick Project Setup** - Generate a complete p5.js 2.x project structure in seconds
- **IntelliSense & Autocomplete** - Autocomplete support for most p5.js functions with parameter hints and documentation
- **Hover Documentation** - Hover over any p5.js function to see detailed documentation and parameter information
- **Signature Help** - Get parameter hints as you type function calls
- **Flexible Library Options** - Choose between online (CDN) or offline (local files) library loading
- **Minimal Templates** - Start with clean, bare-bones templates ready for your creative code
- **Addon Support** - Optionally include p5.sound for audio functionality
- **Library Versions** - Select between minified or full p5.js library for offline projects
- **Context Menu Integration** - Create projects directly from the Explorer context menu
- **Smart Project Structure** - Automatically creates organized folders for assets, CSS, and JavaScript
- **Extension Pack** - Includes Live Server extension for easy local development

## Requirements

- Visual Studio Code 1.74.0 or higher
- No additional dependencies required

## Usage

### Create a New Project

1. **From Command Palette:**
   - Press `Ctrl+Shift+P` (or `Cmd+Shift+P` on macOS)
   - Type "Create a new p5.js 2.x Project"
   - Select the command
   - Choose a parent folder for your project
   - Follow the prompts to configure your project

2. **From Explorer Context Menu:**
   - Right-click on a folder in the Explorer
   - Select "Create p5.js 2.x Project Here"
   - Follow the prompts to configure your project

### Project Configuration Options

When creating a project, you'll be prompted to choose:

- **Project Name** - Name for your project folder
- **Library Loading Method:**
  - **Online (CDN)** - Loads p5.js from CDN (requires internet, smaller project size)
  - **Offline (Local)** - Includes p5.js files in your project (works offline, larger project size)
- **Library Version** (offline only):
  - **Minified** - Smaller file size, faster loading (recommended for production)
  - **Full** - Includes friendly error messages (better for development and learning)
- **Addons:**
  - **Include p5.sound** - Adds audio functionality to your project
  - **Basic p5.js only** - Core functionality only

### Generated Project Structure

```
your-project/
├── index.html          # Main HTML file
├── sketch.js           # Your p5.js sketch code
├── css/
│   └── style.css       # Project styles
├── js/                 # (offline projects only)
│   └── p5.min.js       # p5.js library
│   └── addons/         # (if addons included)
│       └── p5.sound.min.js
├── assets/             # Place images, sounds, data files here
└── README.md           # Project documentation
```

## Getting Started with p5.js 2.0

This extension generates projects using **p5.js 2.4.0**, the latest version of the p5.js library. Learn more at [p5js.org](https://p5js.org/).

### Running Your Project

1. Open `index.html` in your web browser
2. Start editing `sketch.js` to create your artwork
3. Refresh the browser to see your changes

### Autocomplete & IntelliSense

The extension automatically provides autocomplete for p5.js 2.0 functions when working in:
- Files named `sketch.js` or matching `*.p5.js` patterns
- JavaScript files in directories containing `index.html` with p5.js references
- Files containing p5.js function patterns (setup, draw, createCanvas, etc.)

**Features:**
- **Autocomplete**: Type any p5.js function name to see suggestions with signatures
- **Parameter Hints**: See parameter types and descriptions as you type
- **Hover Documentation**: Hover over any p5.js function to see full documentation with direct links to the official reference
- **Signature Help**: Press `Ctrl+Shift+Space` (or `Cmd+Shift+Space` on macOS) when typing a function to see parameter hints

Function definitions are based on the [p5.js 2.0 Reference](https://p5js.org/reference/). Most commonly used functions are included. Hover documentation includes direct links to each function's reference page.

### Local Development Server

For projects with media files, use a local server. **Live Server is included in this extension pack**, so you can:

1. Right-click on `index.html` → "Open with Live Server"
2. Or use the Live Server button in the status bar

Alternatively, you can use command line tools:

```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx http-server
```

Then open `http://localhost:8000` (or the port shown) in your browser.

## Resources

- [p5.js 2.0 Website](https://p5js.org/)
- [p5.js Reference](https://p5js.org/reference/)
- [p5.js Examples](https://p5js.org/examples/)
- [p5.js Community](https://discourse.processing.org/c/p5js)
- [p5.js GitHub](https://github.com/processing/p5.js)

## Extension Settings

This extension does not add any VS Code settings. All configuration is done through the project creation wizard.

## Release Notes

### 1.1.6

- Reference links in hover documentation now point to [p5js.org/reference](https://p5js.org/reference/), which now hosts the p5.js 2.x reference (previously beta.p5js.org)
- Fixed broken reference links for constants (`PI`, `TWO_PI`, `WEBGL`, `VERSION`, etc.) and `p5.Shader` methods (`modify()`, `setUniform()`, `copyToContext()`, `inspectHooks()`)

### 1.1.5

- Updated p5.js library to version **2.4.0** for both CDN (online) and local library files (offline, minified and full)
- Updated p5.sound library to version **0.4.2** for both CDN (online) and local library files (offline)
- Added autocomplete, hover documentation and parameter hints for the new p5.js 2.4 `loadingAnimation()` function

### 1.1.4

- Fixed autocomplete, hover documentation and parameter hints for `createVector()`
- Added autocomplete for over 100 missing functions, including `push()`, `pop()`, `sin()`, `cos()`, `frameRate()`, `loadJSON()`, `lerpColor()`, `rotateX()`, `rotateY()`, `rotateZ()` and more
- Added autocomplete for 3D lights and camera functions: `lights()`, `ambientLight()`, `pointLight()`, `camera()`, `perspective()`, `orbitControl()`, etc.
- Added autocomplete for p5.js 2.x shader and compute functions: `buildMaterialShader()`, `buildFilterShader()`, `buildComputeShader()`, `compute()`, `createStorage()`, etc.
- Updated function categories in hover documentation to match the p5.js reference

### 1.1.3

- Updated p5.js library to version **2.3.4** for both CDN (online) and local library files (offline, minified and full)
- Updated p5.sound library to version **0.4.1** for both CDN (online) and local library files (offline)

### 1.1.2

- Updated p5.js library to version **2.2.3** for both CDN (online) and local library files (offline, minified and full)
- Updated p5.sound library to version **0.3.0** for both CDN (online) and local library files (offline)

### 1.1.1

- Updated p5.js library to version **2.2.2** for both CDN (online) and local library files (offline, minified and full)
- p5.sound remains at version 0.2.0

### 1.1.0

- Updated p5.js library to version **2.2.1** for both CDN (online) and local library files (offline, minified and full)
- p5.sound remains at version 0.2.0

### 1.0.9

- Added autocomplete support for base shader functions: `baseColorShader()`, `baseMaterialShader()`, `baseNormalShader()`, `baseStrokeShader()`, `baseFilterShader()`, `imageShader()`
- Added autocomplete for shader methods: `modify()`, `setUniform()`, `inspectHooks()`, `copyToContext()`
- Added autocomplete for Strands hook functions used inside `shader.modify()`
- Added autocomplete for uniform creation functions: `uniformFloat()`, `uniformInt()`, `uniformVector2()`, etc.
- Added additional material functions: `ambientMaterial()`, `emissiveMaterial()`, `specularMaterial()`, `normalMaterial()`, `shininess()`, `metalness()`, `texture()`, `textureMode()`, `textureWrap()`

### 1.0.8

- Updated p5.js library to version 2.1.2 for both CDN and local library files (minified and non-minified)

### 1.0.7

- Updated p5.sound library to version 0.2.0 (compatible with p5.js 2.1.2) for both minified and non-minified local files

### 1.0.6

- Updated p5.js library to version 2.1.1 for both CDN and local library files

### 1.0.5

- Fixed reference links in hover documentation to navigate directly to specific function pages

### 1.0.4

- Fixed extension activation so autocomplete and hover documentation work properly

### 1.0.3

- Added Live Server extension to extension pack for easy local development

### 1.0.2

- Added IntelliSense and autocomplete support for most p5.js functions
- Added hover documentation for p5.js functions
- Added signature help with parameter hints
- Automatic detection of p5.js project files for autocomplete activation
- Removed deprecated `preload()` function from autocomplete

### 1.0.1

- Updated display name to "p5.js 2.x Project Generator"

### 1.0.0

Initial release of p5.js Project Generator
- Generate p5.js 2.x projects with online/offline library options
- Support for p5.sound addon
- Minimal, clean project templates
- Context menu integration for quick project creation

## Contributing

Issues and pull requests are welcome! Please feel free to contribute to make this extension better.

## License

This VS Code extension is open source and licensed under the MIT License. 
The p5.js library (which this extension helps you work with) is licensed under the LGPL 2.1 license.

---

