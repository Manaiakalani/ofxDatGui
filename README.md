<div align="center">
  <img src="ofxaddons_thumbnail.png" alt="ofxDatGui: a high-resolution GUI for openFrameworks" width="540" />
  <h1>ofxDatGui</h1>
  <p><strong>A simple to use, fully customizable, high-resolution graphical user interface addon for <a href="https://openframeworks.cc/">openFrameworks</a>.</strong></p>
  <p>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT" /></a>
    <img src="https://img.shields.io/badge/openFrameworks-0.12-important" alt="Built for openFrameworks 0.12" />
    <img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey" alt="Platforms: Windows, macOS, Linux" />
  </p>
  <p>
    <a href="#features">Features</a> &middot;
    <a href="#installation">Installation</a> &middot;
    <a href="#quick-start">Quick start</a> &middot;
    <a href="#themes">Themes</a> &middot;
    <a href="#examples">Examples</a> &middot;
    <a href="#documentation">Documentation</a> &middot;
    <a href="#license">License</a>
  </p>
</div>

**ofxDatGui** is a **simple to use**, fully customizable, high-resolution GUI for [openFrameworks](https://openframeworks.cc/), inspired by the popular JavaScript [dat.GUI](https://github.com/dataarts/dat.gui) interface. It gives C++ openFrameworks sketches click-and-toggle buttons, sliders, dropdowns, color pickers, folders, and live value monitors with a few lines of code.

> **Fork note:** this repository is [Manaiakalani's fork](https://github.com/Manaiakalani/ofxDatGui) of [braitsch/ofxDatGui](https://github.com/braitsch/ofxDatGui) by Stephen Braitsch. It carries the upstream addon plus fixes to build on **openFrameworks 0.12** and to render labels reliably on shared GL 4.3 contexts. The [upstream documentation](https://braitsch.github.io/ofxDatGui/) and [gallery](https://braitsch.github.io/ofxDatGui/gallery.html) still describe the component API.

## Features

- Click & toggle (on/off) buttons
- Text input fields
- Color pickers
- Sliders and range sliders, including `ofParameter` binding
- Dropdown menus
- Scroll views
- Button matrices and 2D coordinate pads
- Value plotters, waveform monitors, and a framerate monitor
- Folders to group components together
- Optional header and footer to title, drag, collapse, and expand the GUI
- Stock themes plus full customization of colors, fonts, sizes, and layout

## What this fork changes

- **openFrameworks 0.12 support**: headers and sources qualify `std::string`, `std::vector`, and `std::shared_ptr`, because openFrameworks 0.12 dropped its global `using namespace std;` from public headers.
- **Per-label VBO drawing**: each label is drawn with its own VBO instead of going through the renderer's single shared `meshVbo`, which aliased when many labels were drawn in one frame on a shared GL 4.3 context.
- Everything else, including the bundled `ofxSmartFont`, fonts, and icons, follows upstream. A legacy patch for openFrameworks 0.10.1 is kept in [`ofx_0.10.1.patch`](ofx_0.10.1.patch).

## Requirements

- [openFrameworks](https://openframeworks.cc/download/) **0.12.x** (built and verified against 0.12.0)
- A C++ toolchain supported by openFrameworks on Windows, macOS, or Linux
- No external dependencies beyond openFrameworks itself

## Installation

1. Clone this repository into your openFrameworks `addons/` folder:

   ```bash
   cd openFrameworks/addons
   git clone https://github.com/Manaiakalani/ofxDatGui.git
   ```

2. Create a project with openFrameworks' **projectGenerator** (or reuse one of the bundled examples) and add **ofxDatGui** to its addons. With the projectGenerator that means adding `ofxDatGui` to the addons list; with a Makefile project it means adding `ofxDatGui` to `addons.make`:

   ```
   ofxDatGui
   ```

3. Copy the `ofxbraitsch/` asset folder into your app's `bin/data/` directory. Every example ships its own copy under `example-*/bin/data/ofxbraitsch/`; the addon needs the fonts and icons at runtime:

   ```
   bin/data/ofxbraitsch/
   ├── fonts/Verdana.ttf
   └── ofxdatgui/   # icons and the color-picker rainbow
   ```

   If your assets live somewhere else, point the addon at them before creating components:

   ```cpp
   ofxDatGui::setAssetPath(ofToDataPath("your/custom/path/"));
   ```

4. Build and run your project as usual (Visual Studio on Windows, Xcode on macOS, `make` on Linux).

## Quick start

Add the GUI to your `ofApp`. The snippet below mirrors [`example-AllComponentsGui`](example-AllComponentsGui/src/ofApp.cpp), which is the best starting point.

**`ofApp.h`**

```cpp
#pragma once

#include "ofMain.h"
#include "ofxDatGui.h"

class ofApp : public ofBaseApp {
public:
    void setup();
    void update();
    void draw();

    void onButtonEvent(ofxDatGuiButtonEvent e);
    void onSliderEvent(ofxDatGuiSliderEvent e);
    void onToggleEvent(ofxDatGuiToggleEvent e);

    ofxDatGui* gui = nullptr;
};
```

**`ofApp.cpp`**

```cpp
#include "ofApp.h"

void ofApp::setup() {
    // Anchor the GUI to a corner, or pass explicit x/y coordinates.
    gui = new ofxDatGui(ofxDatGuiAnchor::TOP_RIGHT);

    gui->addHeader(":: drag me to reposition ::");
    gui->addButton("click");
    gui->addToggle("toggle fullscreen", true);
    gui->addSlider("opacity", 0, 100, 100);
    gui->addColorPicker("color picker", ofColor::fromHex(0xeeeeee));
    gui->addBreak();

    // Folders group related components. Call expand() after adding items.
    ofxDatGuiFolder* folder = gui->addFolder("white folder", ofColor::white);
    folder->addTextInput("** input", "nested input field");
    folder->addSlider("** slider", 0, 100);
    folder->addToggle("** toggle");
    folder->expand();

    gui->addFooter();

    // Register callbacks on the GUI or on individual components.
    gui->onButtonEvent(this, &ofApp::onButtonEvent);
    gui->onToggleEvent(this, &ofApp::onToggleEvent);
    gui->onSliderEvent(this, &ofApp::onSliderEvent);
}

void ofApp::update() {
    gui->update();
}

void ofApp::draw() {
    gui->draw();
}

void ofApp::onButtonEvent(ofxDatGuiButtonEvent e) {
    ofLogNotice() << "button: " << e.target->getLabel();
}

void ofApp::onToggleEvent(ofxDatGuiToggleEvent e) {
    ofLogNotice() << e.target->getLabel() << " checked: " << e.checked;
}

void ofApp::onSliderEvent(ofxDatGuiSliderEvent e) {
    ofLogNotice() << e.target->getLabel() << " = " << e.value;
}
```

Call `gui->setAutoDraw(true)` if you prefer the GUI to update and draw itself at a given priority instead of calling `update()` and `draw()` from your app. `gui->setOpacity(float)` changes the whole panel's opacity, `gui->setWidth(int, float)` resizes it, and `gui->collapse()`, `expand()`, and `toggle()` control visibility.

### Components at a glance

| Component | Add with | Event |
|---|---|---|
| Label / break | `addLabel()`, `addBreak()` | none |
| Button / toggle | `addButton()`, `addToggle(label, state)` | `onButtonEvent`, `onToggleEvent` |
| Slider / range slider | `addSlider(label, min, max[, value])`, `addSlider(ofParameter<float>&)` | `onSliderEvent` |
| Text input | `addTextInput(label, value)` | `onTextInputEvent` |
| Dropdown | `addDropdown(label, options)` | `onDropdownEvent` |
| Color picker | `addColorPicker(label, color)` | `onColorPickerEvent` |
| 2D pad | `add2dPad(label)` | `on2dPadEvent` |
| Matrix | `addMatrix(label, numButtons, showLabels)` | `onMatrixEvent` |
| Waveform / value plotter / FRM | `addWaveMonitor()`, `addValuePlotter()`, `addFRM()` | none |
| Folder / header / footer | `addFolder()`, `addHeader()`, `addFooter()` | none |

Components can also be created standalone (outside a `ofxDatGui` panel) and positioned individually, as shown in [`example-AllComponents`](example-AllComponents/src/ofApp.cpp).

## Themes

ofxDatGui ships with a default theme and seven stock alternatives. Apply one with `setTheme()`:

```cpp
gui->setTheme(new ofxDatGuiThemeMidnight());
```

Available themes: `ofxDatGuiTheme` (default), `ofxDatGuiThemeSmoke`, `ofxDatGuiThemeWireframe`, `ofxDatGuiThemeMidnight`, `ofxDatGuiThemeAqua`, `ofxDatGuiThemeCharcoal`, `ofxDatGuiThemeAutumn`, and `ofxDatGuiThemeCandy`. To build your own, subclass `ofxDatGuiTheme` and override its settings; see [`src/themes/ofxDatGuiTheme.h`](src/themes/ofxDatGuiTheme.h) and [`ofxDatGuiThemes.h`](src/themes/ofxDatGuiThemes.h).

## Examples

Seventeen runnable examples live in this repository. Open the folder with projectGenerator or build it with the included Xcode project or Makefile, then run it from its own `bin/` directory so the `ofxbraitsch` assets resolve.

| Example | Shows |
|---|---|
| [`example-AllComponentsGui`](example-AllComponentsGui) | One panel with every component, folders, header/footer, callbacks, theme cycling |
| [`example-AllComponents`](example-AllComponents) | Components instantiated individually and positioned manually |
| [`example-Buttons`](example-Buttons), [`example-ColorPickers`](example-ColorPickers), [`example-DropdownMenus`](example-DropdownMenus), [`example-Folders`](example-Folders), [`example-Matrices`](example-Matrices), [`example-RangeSliders`](example-RangeSliders), [`example-ScrollView`](example-ScrollView), [`example-TextInputs`](example-TextInputs), [`example-2dPads`](example-2dPads), [`example-FramerateMonitor`](example-FramerateMonitor), [`example-TimeGraph`](example-TimeGraph) | One component family each |
| [`example-DataBinding`](example-DataBinding), [`example-ofParameter`](example-ofParameter) | Binding controls to variables and `ofParameter` |
| [`example-xGenerativeLines`](example-xGenerativeLines), [`example-xOscillatingPolygon`](example-xOscillatingPolygon) | Complete sketches driven by an ofxDatGui panel |

## Documentation

- **[Upstream ofxDatGui documentation](https://braitsch.github.io/ofxDatGui/)**: API reference, component guides, and screenshots
- **[Upstream gallery](https://braitsch.github.io/ofxDatGui/gallery.html)**: projects made with ofxDatGui
- **[openFrameworks forum thread](https://forum.openframeworks.cc/t/ofxdatgui-a-new-user-interface-for-of/20553)**: discussion and announcements
- [`history.md`](history.md): upstream changelog through v1.20
- [`roadmap.md`](roadmap.md): upstream planned features and components

## Contributing

Issues and pull requests about this fork, especially openFrameworks 0.12 builds and rendering fixes, are welcome here. General ofxDatGui feature requests, API questions, and documentation fixes belong upstream at [braitsch/ofxDatGui](https://github.com/braitsch/ofxDatGui/issues). Please include your openFrameworks version, platform, and compiler with any bug report.

## Credits & License

ofxDatGui was created by **Stephen Braitsch** ([braitsch.io](https://braitsch.io/)) and is maintained upstream at [braitsch/ofxDatGui](https://github.com/braitsch/ofxDatGui). This fork is maintained by [Manaiakalani](https://github.com/Manaiakalani).

Released under the [MIT License](LICENSE). Copyright (C) 2015 Stephen Braitsch. The original license text is also kept in [`license.txt`](license.txt).
