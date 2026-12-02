# Change Log

All notable changes to the "p5.js 2.x Project Generator" extension will be documented in this file.

## [1.1.6]

- Reference links in hover documentation now point to [p5js.org/reference](https://p5js.org/reference/), which now hosts the p5.js 2.x reference (previously beta.p5js.org)
- Fixed broken reference links for constants (`PI`, `TWO_PI`, `WEBGL`, `VERSION`, etc.) and `p5.Shader` methods (`modify()`, `setUniform()`, `copyToContext()`, `inspectHooks()`)

## [1.1.5]

- Updated p5.js library to version **2.4.0** for both CDN (online) and local library files (offline, minified and full)
- Updated p5.sound library to version **0.4.2** for both CDN (online) and local library files (offline)
- Added autocomplete, hover documentation and parameter hints for the new p5.js 2.4 `loadingAnimation()` function

## [1.1.4]

- Fixed autocomplete, hover documentation and parameter hints for `createVector()` ([#3](https://github.com/IrtizaNasar/p5-2.vscode/issues/3))
- Added autocomplete for commonly used functions that were missing: `push()`, `pop()`, `sin()`, `cos()`, `tan()`, `asin()`, `acos()`, `atan()`, `atan2()`, `degrees()`, `radians()`, `angleMode()`, `frameRate()`, `print()`, `cursor()`, `noCursor()`, `rotateX()`, `rotateY()`, `rotateZ()`, `randomGaussian()`, `noiseDetail()`, `lerpColor()`, `red()`, `green()`, `blue()`, `hue()`, `saturation()`, `brightness()`, `loadPixels()`, `updatePixels()`, `doubleClicked()`, `createA()`, `createCapture()`, `createColorPicker()`
- Added autocomplete for loading and saving functions: `loadJSON()`, `loadStrings()`, `loadTable()`, `loadXML()`, `loadBytes()`, `loadBlob()`, `httpGet()`, `httpPost()`, `httpDo()`, `save()`, `saveJSON()`, `saveStrings()`, `saveTable()`, `createWriter()`
- Added autocomplete for 3D lights and camera functions: `lights()`, `noLights()`, `ambientLight()`, `directionalLight()`, `pointLight()`, `spotLight()`, `imageLight()`, `panorama()`, `camera()`, `perspective()`, `ortho()`, `frustum()`, `createCamera()`, `setCamera()`, `orbitControl()`, `debugMode()`
- Added autocomplete for p5.js 2.x shader and compute functions: `buildMaterialShader()`, `buildColorShader()`, `buildNormalShader()`, `buildStrokeShader()`, `buildFilterShader()`, `buildComputeShader()`, `loadMaterialShader()`, `loadColorShader()`, `loadNormalShader()`, `loadStrokeShader()`, `compute()`, `createStorage()`, `uniformStorage()`, `getTexture()`, `smoothstep()`, `mix()`
- Added autocomplete for `worldToScreen()`, `screenToWorld()`, `createFramebuffer()`, `describe()`, `describeElement()`, `textOutput()`, `gridOutput()`, `requestPointerLock()` and `exitPointerLock()`
- Updated function categories in hover documentation to match the p5.js reference (e.g. Rendering, IO, Lights, Camera)

## [1.1.3]

- Updated p5.js library to version **2.3.4** for both CDN (online) and local library files (offline, minified and full)
- Updated p5.sound library to version **0.4.1** for both CDN (online) and local library files (offline)

## [1.1.2]

- Updated p5.js library to version 2.2.3 for both CDN (online) and local library files (offline)
- Updated p5.sound library to version 0.3.0 for both CDN (online) and local library files (offline)

## [1.1.1]

- Updated p5.js library to version 2.2.2 for both CDN (online) and local library files (offline)
- p5.sound remains at version 0.2.0

## [1.1.0]

- Updated p5.js library to version 2.2.1 for both CDN (online) and local library files (offline)
- p5.sound remains at version 0.2.0

## [1.0.9]

- Added autocomplete support for base shader functions: `baseColorShader()`, `baseMaterialShader()`, `baseNormalShader()`, `baseStrokeShader()`, `baseFilterShader()`, `imageShader()`
- Added autocomplete for shader methods: `modify()`, `setUniform()`, `inspectHooks()`, `copyToContext()`
- Added autocomplete for Strands hook functions: `getObjectInputs()`, `getWorldInputs()`, `getCameraInputs()`, `getPixelInputs()`, `getFinalColor()`, `combineColors()`, `getColor()`
- Added autocomplete for uniform creation functions: `uniformFloat()`, `uniformInt()`, `uniformVector2()`, `uniformVector3()`, `uniformVector4()`, `uniformTexture()`
- Added additional material functions: `ambientMaterial()`, `emissiveMaterial()`, `specularMaterial()`, `normalMaterial()`, `shininess()`, `metalness()`, `texture()`, `textureMode()`, `textureWrap()`

## [1.0.8]

- Updated p5.js library to version 2.1.2 for both CDN and local library files (minified and non-minified)

## [1.0.7]

- Updated p5.sound library to version 0.2.0 (compatible with p5.js 2.1.2) for both minified and non-minified local files

## [1.0.6]

- Updated p5.js library to version 2.1.1 for both CDN and local library files

## [1.0.5]

- Fixed reference links in hover documentation to navigate directly to specific function pages on beta.p5js.org

## [1.0.4]

- Fixed extension activation so autocomplete and hover documentation work properly

## [1.0.3]

- Added Live Server extension to extension pack for easy local development

## [1.0.2]

- Added IntelliSense and autocomplete support for most p5.js functions
- Added hover documentation for p5.js functions
- Added signature help with parameter hints
- Automatic detection of p5.js project files for autocomplete activation
- Removed deprecated `preload()` function from autocomplete

## [1.0.1]

- Updated display name to "p5.js 2.x Project Generator"

## [1.0.0]

- Initial release
- Generate p5.js 2.x projects with online/offline library options
- Support for p5.sound addon
- Minimal, clean project templates
- Context menu integration for quick project creation
