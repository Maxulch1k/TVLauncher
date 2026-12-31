# TVLauncher
**TVLauncher** is a work-in-progress HTPC application launcher. The design is loosely based on the Roku UI, consisting of a sidebar menu on the left and selectable apps on the right. The program is written in C++ and uses SDL for graphics.

![Screenshot](https://user-images.githubusercontent.com/95071366/210119196-7925ff34-cec6-4d5f-b580-ef59990e83a2.png)

## Current Status
The program has progressed to the point where it can be used in a working HTPC setup. The initial feature roadmap below is complete; appearance, stability, and error handling can continue to improve.

Linux users should [build from source](#building).

There are two configuration files: `layout.xml` and `config.ini`. The `layout.xml` file defines menus and application images, and `config.ini` controls general behavior.

The default layout includes a **Settings** menu. On Linux, Network opens `nm-connection-editor`, Bluetooth opens `blueman-manager`, and System Settings uses KDE System Settings or XFCE Settings Manager. On Windows, the network and Bluetooth entries open the corresponding Windows Settings pages.

### Development Roadmap
- [x] Layout parsing, config parsing, logging, graphics, animations, application cards
- [x] Command-line parsing, file searching, custom backgrounds, application launching
- [x] Audio, gamepad controls, hotkeys, screensaver, and clock
- [x] Config/layout generation, TVLauncher project name, Windows support
- [x] Build, layout, and settings documentation
- [ ] Project logo/icon (intentionally omitted)

## Building
Dependencies: SDL3, SDL3_image, SDL3_ttf, libxml2, fmt, and spdlog.

```bash
mkdir build && cd build
cmake ..
make
```

The included settings icons are copied to the build directory by CMake. Optional fonts, sounds, and media-app artwork are not bundled; install those assets in the build directory or customize `layout.xml` and `config.ini`.

Each `<menu>` in `layout.xml` becomes a sidebar page. Entries specify a title, command, and card. Top-level `<command>` elements create direct sidebar actions. The clock appears in the upper-right and updates once per minute. Use `--config=PATH` and `--layout=PATH` to select config files; `--help` lists all command-line options.
