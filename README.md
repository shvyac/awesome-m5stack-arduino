# Awesome M5Stack Arduino

[日本語版はこちら / Japanese](README.ja.md)

Curated links for developing with [M5Stack](https://m5stack.com/) devices using Arduino (and PlatformIO where noted). For new projects, prefer **M5Unified + M5GFX**; the classic `M5Stack` library is now officially deprecated, but its examples remain useful for older Core boards. Badges show GitHub stats — ⭐ stars, latest release date (YYYY/MM/DD) and last commit — refreshed daily by [shvyac/b](https://github.com/shvyac/b).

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

- [M5Unified](https://github.com/m5stack/M5Unified) ![](https://shvyac.github.io/b/m5stack/M5Unified.svg) — Recommended unified driver for most M5 controllers (LCD, buttons, touch, audio, IMU, power, RTC); 0.3.0 makes rotation 0 the upright orientation on every board and requires M5GFX 0.3.0; 0.3.1 adds `M5.Buzzer` and support for newer boards such as StamP4XHub and CoreMatrix; 0.3.2 (Dec 2026) adds preliminary PaperColor Max and M5Roller72 support and on-screen touch buttons for CoreP4X ([releases](https://github.com/m5stack/M5Unified/releases))
- [M5GFX](https://github.com/m5stack/M5GFX) ![](https://shvyac.github.io/b/m5stack/M5GFX.svg) — Graphics library used by M5Unified (fonts, canvas, displays, board auto-detection)
- [LovyanGFX](https://github.com/lovyan03/LovyanGFX) ![](https://shvyac.github.io/b/lovyan03/LovyanGFX.svg) — Fast SPI/parallel/QSPI LCD and e-paper graphics library for ESP32, RP2040 and SAMD51; the upstream engine of M5GFX, handy for non-M5 displays
- [M5Stack (legacy)](https://github.com/m5stack/M5Stack) ![](https://shvyac.github.io/b/m5stack/M5Stack.svg) — Classic Arduino library for M5Stack Core / Basic / Gray / Fire (officially deprecated; use M5Unified + M5GFX for new code)
- [M5UnitUnified](https://github.com/m5stack/M5UnitUnified) ![](https://shvyac.github.io/b/m5stack/M5UnitUnified.svg) — Unified drivers for Unit-series peripherals
- [M5Chain](https://github.com/m5stack/M5Chain) ![](https://shvyac.github.io/b/m5stack/M5Chain.svg) — Official Arduino library for the daisy-chainable Chain series (Chain Key, Chain Joystick and more)
- [M5Cardputer](https://github.com/m5stack/M5Cardputer) ![](https://shvyac.github.io/b/m5stack/M5Cardputer.svg) — Board library (keyboard etc.) for Cardputer and Cardputer-Adv, built on M5Unified
- [M5Dial](https://github.com/m5stack/M5Dial) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/m5stack/M5Dial.svg) — Board library for M5Dial (round touch display + rotary encoder), built on M5Unified
- [M5StamPLC](https://github.com/m5stack/M5StamPLC) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/m5stack/M5StamPLC.svg) — Official Arduino library for StamPLC, M5Stack's Stamp-S3-based PLC controller
- [StackChan-BSP](https://github.com/m5stack/StackChan-BSP) ![](https://shvyac.github.io/b/m5stack/StackChan-BSP.svg) — Arduino board support package for the official StackChan desktop robot (CoreS3-based; [docs](https://docs.m5stack.com/en/StackChan))
- [M5Module-LLM](https://github.com/m5stack/M5Module-LLM) ![](https://shvyac.github.io/b/m5stack/M5Module-LLM.svg) — Arduino library for the Module LLM (M140) offline AI module ([docs](https://docs.m5stack.com/en/module/Module-LLM))
- [m5stack-avatar](https://github.com/stack-chan/m5stack-avatar) ![](https://shvyac.github.io/b/stack-chan/m5stack-avatar.svg) — Animated avatar-face library (the original Stack-chan face; works with M5Unified)
- [stackchan-arduino](https://github.com/stack-chan/stackchan-arduino) ![](https://shvyac.github.io/b/stack-chan/stackchan-arduino.svg) — Stack-chan library for the Arduino framework (servo control incl. SCS serial servos, settings via YAML on SD), used with m5stack-avatar
- [M5Stack-SD-Updater](https://github.com/tobozo/M5Stack-SD-Updater) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/tobozo/M5Stack-SD-Updater.svg) — Customizable menu system that loads apps from the microSD card; works with M5Stack, M5Unified and ESP32-Chimera-Core
- [gob_unifiedButton](https://github.com/GOB52/gob_unifiedButton) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/GOB52/gob_unifiedButton.svg) — Adds software touch buttons for CoreS3 and Tough that behave like the classic `M5.BtnX` buttons
- [TFT_eSPI](https://github.com/Bodmer/TFT_eSPI) ![](https://shvyac.github.io/b/Bodmer/TFT_eSPI.svg) — Arduino and PlatformIO TFT library optimised for STM32, ESP8266, ESP32, and RP2040
- [ESP8266Audio](https://github.com/earlephilhower/ESP8266Audio) ![](https://shvyac.github.io/b/earlephilhower/ESP8266Audio.svg) — Plays MP3, AAC, FLAC, WAV, MIDI and more on ESP32 / ESP8266 / Pico; used by the M5Unified MP3 and web radio examples (GPL-3.0)
- [arduino-esp32](https://github.com/espressif/arduino-esp32) ![](https://shvyac.github.io/b/espressif/arduino-esp32.svg) — Espressif's official Arduino core for ESP32 / S3 / C3 / C5 / C6 / H2 / P4 / S31, which the M5Stack board package is built on; 4.0.0 (ESP-IDF v6.1.1) is a new major version, so check which core your board package uses before porting sketches

## Examples

- [M5Unified examples](https://github.com/m5stack/M5Unified/tree/master/examples) — Basic and Advanced sketches (display, button, touch, speaker, mic, IMU, RTC)
- [M5GFX examples](https://github.com/m5stack/M5GFX/tree/master/examples) — Graphics demos
- [M5Stack library examples](https://github.com/m5stack/M5Stack/tree/master/examples) — Legacy Core examples (Basics, Modules, and more)
- [lv_m5_emulator](https://github.com/m5stack/lv_m5_emulator) ![](https://shvyac.github.io/b/m5stack/lv_m5_emulator.svg) — Run LVGL (v8 / v9) UIs for M5 devices on your PC via PlatformIO + M5GFX (Fire, Core2, CoreS3, Dial, Tab5; EEZ Studio support)
- [StackChan](https://github.com/m5stack/StackChan) ![](https://shvyac.github.io/b/m5stack/StackChan.svg) — Official open-source StackChan resources: robot firmware, remote-controller firmware, iOS/Android app and server source
- [Launcher](https://github.com/bmorcelli/Launcher) ![](https://shvyac.github.io/b/bmorcelli/Launcher.svg) — Firmware launcher for M5Stack and other ESP32 devices; installs apps from SD card or over the air (M5Burner or GitHub links)
- [furble](https://github.com/gkoh/furble) ![](https://shvyac.github.io/b/gkoh/furble.svg) — PlatformIO project that turns M5StickC-series and Core2 devices into a Bluetooth shutter remote for Fujifilm, Canon, Ricoh, Nikon and Sony cameras; a practical M5Unified example
- [M5Stack_FlipBookSD](https://github.com/GOB52/M5Stack_FlipBookSD) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/GOB52/M5Stack_FlipBookSD.svg) — Streams video files in their original format from the SD card on M5Stack

## Hardware & schematics

- [M5_Hardware](https://github.com/m5stack/M5_Hardware) ![](https://shvyac.github.io/b/m5stack/M5_Hardware.svg) — Current open hardware repository (PCB designs, 2D/3D structure files, KiCad symbol/footprint/3D libraries)
- [M5-Schematic](https://github.com/m5stack/M5-Schematic) ![](https://shvyac.github.io/b/m5stack/M5-Schematic.svg) — Schematics for Cores, Modules, and Units (archived, still useful)
- [M5 Core Basic schematic (2017)](https://github.com/m5stack/M5-Schematic/blob/master/Core/Basic/M5-Core-Schematic(20171206).pdf) — Original Core/Basic PDF
- [Basic product docs](https://docs.m5stack.com/en/core/basic) — Pin maps and current schematic links on m5-docs

## Community

- [M5Stack Community Forum](https://community.m5stack.com/) — Official forum (Arduino under Software)
- [日本語フォーラム](https://community.m5stack.com/category/14/%E6%97%A5%E6%9C%AC%E8%AA%9E%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A9%E3%83%A0) — Japanese community section
- [m5stack on GitHub](https://github.com/m5stack) — Official organization repositories
- [awesome-m5stack-cardputer](https://github.com/terremoth/awesome-m5stack-cardputer) ![](https://shvyac.github.io/b/terremoth/awesome-m5stack-cardputer.svg) — Community awesome list of Cardputer firmware, libraries and accessories

## shvyac's awesome lists

All curated lists maintained by [shvyac](https://github.com/shvyac):

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
