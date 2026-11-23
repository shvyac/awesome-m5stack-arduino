# Awesome M5Stack Arduino

[日本語版はこちら / Japanese](README.ja.md)

Curated links for developing with [M5Stack](https://m5stack.com/) devices using Arduino (and PlatformIO where noted). For new projects, prefer **M5Unified + M5GFX**; the classic `M5Stack` library is now officially deprecated, but its examples remain useful for older Core boards. ⭐ badges show live GitHub star counts (via shields.io); release badges show the date of the latest GitHub release (YYYY/MM/DD, as of the last refresh); last-commit badges show live commit activity (via shields.io).

## Official

- [m5-docs](https://docs.m5stack.com/) — Official documentation (products, Arduino, APIs)
- [Arduino Board Manager](https://docs.m5stack.com/en/arduino/arduino_board) — Install boards with Additional Board Manager URL `https://static-cdn.m5stack.com/resource/arduino/package_m5stack_index.json`
- [Arduino Library Manager](https://docs.m5stack.com/en/arduino/arduino_library) — Install M5 driver libraries from the IDE
- [Getting started](https://docs.m5stack.com/en/start) — M5Stack Developer Center landing page (Arduino, UiFlow2, ESP-IDF and other toolchains)
- [M5Unified Hello World](https://docs.m5stack.com/en/arduino/m5unified/helloworld) — First sketch with the unified API
- [PlatformIO + M5Unified](https://docs.m5stack.com/en/arduino/m5unified/intro_vscode) — VS Code / PlatformIO setup ([日本語](https://docs.m5stack.com/ja/arduino/m5unified/intro_vscode))
- [Release History](https://docs.m5stack.com/en/history) — New product launches by date (check here for newly supported boards and Units)
- [M5Stack shop](https://shop.m5stack.com/) — Hardware catalog

## Libraries

- [M5Unified](https://github.com/m5stack/M5Unified) ![GitHub stars](https://img.shields.io/github/stars/m5stack/M5Unified?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F06-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/m5stack/M5Unified?style=flat) — Recommended unified driver for most M5 controllers (LCD, buttons, touch, audio, IMU, power, RTC); 0.3.0 makes rotation 0 the upright orientation on every board and requires M5GFX 0.3.0 ([releases](https://github.com/m5stack/M5Unified/releases))
- [M5GFX](https://github.com/m5stack/M5GFX) ![GitHub stars](https://img.shields.io/github/stars/m5stack/M5GFX?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F06-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/m5stack/M5GFX?style=flat) — Graphics library used by M5Unified (fonts, canvas, displays, board auto-detection)
- [LovyanGFX](https://github.com/lovyan03/LovyanGFX) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/lovyan03/LovyanGFX?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F06-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/lovyan03/LovyanGFX?style=flat) — Fast SPI/parallel/QSPI LCD and e-paper graphics library for ESP32, RP2040 and SAMD51; the upstream engine of M5GFX, handy for non-M5 displays
- [M5Stack (legacy)](https://github.com/m5stack/M5Stack) ![GitHub stars](https://img.shields.io/github/stars/m5stack/M5Stack?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2023%2F09%2F20-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/m5stack/M5Stack?style=flat) — Classic Arduino library for M5Stack Core / Basic / Gray / Fire (officially deprecated; use M5Unified + M5GFX for new code)
- [M5UnitUnified](https://github.com/m5stack/M5UnitUnified) ![GitHub stars](https://img.shields.io/github/stars/m5stack/M5UnitUnified?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F25-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/m5stack/M5UnitUnified?style=flat) — Unified drivers for Unit-series peripherals
- [M5Cardputer](https://github.com/m5stack/M5Cardputer) ![GitHub stars](https://img.shields.io/github/stars/m5stack/M5Cardputer?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F06%2F08-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/m5stack/M5Cardputer?style=flat) — Board library (keyboard etc.) for Cardputer and Cardputer-Adv, built on M5Unified
- [StackChan-BSP](https://github.com/m5stack/StackChan-BSP) ![GitHub stars](https://img.shields.io/github/stars/m5stack/StackChan-BSP?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F21-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/m5stack/StackChan-BSP?style=flat) — Arduino board support package for the official StackChan desktop robot (CoreS3-based; [docs](https://docs.m5stack.com/en/StackChan))
- [M5Module-LLM](https://github.com/m5stack/M5Module-LLM) ![GitHub stars](https://img.shields.io/github/stars/m5stack/M5Module-LLM?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F09%2F05-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/m5stack/M5Module-LLM?style=flat) — Arduino library for the Module LLM (M140) offline AI module ([docs](https://docs.m5stack.com/en/module/Module-LLM))
- [m5stack-avatar](https://github.com/stack-chan/m5stack-avatar) ![GitHub stars](https://img.shields.io/github/stars/stack-chan/m5stack-avatar?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2024%2F09%2F13-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/stack-chan/m5stack-avatar?style=flat) — Animated avatar-face library (the original Stack-chan face; works with M5Unified)
- [stackchan-arduino](https://github.com/stack-chan/stackchan-arduino) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/stack-chan/stackchan-arduino?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F07%2F29-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/stack-chan/stackchan-arduino?style=flat) — Stack-chan library for the Arduino framework (servo control incl. SCS serial servos, settings via YAML on SD), used with m5stack-avatar
- [TFT_eSPI](https://github.com/Bodmer/TFT_eSPI) ![GitHub stars](https://img.shields.io/github/stars/Bodmer/TFT_eSPI?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2024%2F03%2F06-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Bodmer/TFT_eSPI?style=flat) — Arduino and PlatformIO TFT library optimised for STM32, ESP8266, ESP32, and RP2040
- [arduino-esp32](https://github.com/espressif/arduino-esp32) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/espressif/arduino-esp32?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F09%2F18-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/espressif/arduino-esp32?style=flat) — Espressif's official Arduino core for ESP32 / S3 / C3 / C5 / C6 / H2 / P4, which the M5Stack board package is built on

## Examples

- [M5Unified examples](https://github.com/m5stack/M5Unified/tree/master/examples) — Basic and Advanced sketches (display, button, touch, speaker, mic, IMU, RTC)
- [M5GFX examples](https://github.com/m5stack/M5GFX/tree/master/examples) — Graphics demos
- [M5Stack library examples](https://github.com/m5stack/M5Stack/tree/master/examples) — Legacy Core examples (Basics, Modules, and more)
- [lv_m5_emulator](https://github.com/m5stack/lv_m5_emulator) ![GitHub stars](https://img.shields.io/github/stars/m5stack/lv_m5_emulator?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/m5stack/lv_m5_emulator?style=flat) — Run LVGL (v8 / v9) UIs for M5 devices on your PC via PlatformIO + M5GFX (Fire, Core2, CoreS3, Dial, Tab5; EEZ Studio support)
- [StackChan](https://github.com/m5stack/StackChan) ![GitHub stars](https://img.shields.io/github/stars/m5stack/StackChan?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/m5stack/StackChan?style=flat) — Official open-source StackChan resources: robot firmware, remote-controller firmware, iOS/Android app and server source

## Hardware & schematics

- [M5_Hardware](https://github.com/m5stack/M5_Hardware) ![GitHub stars](https://img.shields.io/github/stars/m5stack/M5_Hardware?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/m5stack/M5_Hardware?style=flat) — Current open hardware repository (PCB designs, 2D/3D structure files, KiCad symbol/footprint/3D libraries)
- [M5-Schematic](https://github.com/m5stack/M5-Schematic) ![GitHub stars](https://img.shields.io/github/stars/m5stack/M5-Schematic?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/m5stack/M5-Schematic?style=flat) — Schematics for Cores, Modules, and Units (archived, still useful)
- [M5 Core Basic schematic (2017)](https://github.com/m5stack/M5-Schematic/blob/master/Core/Basic/M5-Core-Schematic(20171206).pdf) — Original Core/Basic PDF
- [Basic product docs](https://docs.m5stack.com/en/core/basic) — Pin maps and current schematic links on m5-docs

## Community

- [M5Stack Community Forum](https://community.m5stack.com/) — Official forum (Arduino under Software)
- [日本語フォーラム](https://community.m5stack.com/category/14/%E6%97%A5%E6%9C%AC%E8%AA%9E%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A9%E3%83%A0) — Japanese community section
- [m5stack on GitHub](https://github.com/m5stack) — Official organization repositories

## shvyac's awesome lists

All curated lists maintained by [shvyac](https://github.com/shvyac):

- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-AI-Powered-Executive-Dashboards?style=flat&label=%E2%AD%90)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ai-tool-for-mechanical-engineering?style=flat&label=%E2%AD%90)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-audio-softwares?style=flat&label=%E2%AD%90)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-azure-ai-dynamics365-security?style=flat&label=%E2%AD%90)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ballroom-dance?style=flat&label=%E2%AD%90)
- [awesome-cad-cae](https://github.com/shvyac/awesome-cad-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-cad-cae?style=flat&label=%E2%AD%90)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-cms-ai?style=flat&label=%E2%AD%90)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-dashboards-visualization?style=flat&label=%E2%AD%90)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ghost-artists?style=flat&label=%E2%AD%90)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-hamradio?style=flat&label=%E2%AD%90)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-hpc?style=flat&label=%E2%AD%90)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-iso27001-isms-tools?style=flat&label=%E2%AD%90)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-local-llm?style=flat&label=%E2%AD%90)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-m5stack-arduino?style=flat&label=%E2%AD%90)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-map-gis?style=flat&label=%E2%AD%90)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-mcp-ai?style=flat&label=%E2%AD%90)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-meshless-cae?style=flat&label=%E2%AD%90)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-online-services?style=flat&label=%E2%AD%90)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-open-source-solvers?style=flat&label=%E2%AD%90)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-osint-ai?style=flat&label=%E2%AD%90)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-physical-ai-kaizen?style=flat&label=%E2%AD%90)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-quantum?style=flat&label=%E2%AD%90)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-redmine-ai?style=flat&label=%E2%AD%90)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-requirements-system-ai?style=flat&label=%E2%AD%90)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-trading-stock?style=flat&label=%E2%AD%90)
