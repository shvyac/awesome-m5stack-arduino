# Awesome M5Stack Arduino（日本語）

[English README](README.md)

[M5Stack](https://m5stack.com/) デバイスを Arduino（および記載がある場合は PlatformIO）で開発するための厳選リンク集。新規プロジェクトでは **M5Unified + M5GFX** を推奨。クラシックな `M5Stack` ライブラリは公式に非推奨（deprecated）となりましたが、古い Core 向けサンプルとしては引き続き有用です。⭐ バッジは GitHub のスター数をリアルタイム表示します(shields.io)。release バッジは GitHub の最新リリース日(YYYY/MM/DD、最終更新時点)を示します。last commit バッジは最新コミット日をリアルタイム表示します(shields.io)。

## 目次

- [公式](#公式)
- [ライブラリ](#ライブラリ)
- [サンプル](#サンプル)
- [ハードウェアと回路図](#ハードウェアと回路図)
- [コミュニティ](#コミュニティ)
- [shvyac の awesome リスト](#shvyac-の-awesome-リスト)

---

## 公式

- [m5-docs](https://docs.m5stack.com/) — 公式ドキュメント（製品、Arduino、API）
- [Arduino Board Manager](https://docs.m5stack.com/en/arduino/arduino_board) — Additional Board Manager URL `https://static-cdn.m5stack.com/resource/arduino/package_m5stack_index.json` でボードをインストール
- [Arduino Library Manager](https://docs.m5stack.com/en/arduino/arduino_library) — IDE から M5 ドライバライブラリをインストール
- [Getting started](https://docs.m5stack.com/en/start) — M5Stack Developer Center のトップページ（Arduino、UiFlow2、ESP-IDF などのツールチェーン）
- [M5Unified Hello World](https://docs.m5stack.com/en/arduino/m5unified/helloworld) — 統合 API による最初のスケッチ
- [PlatformIO + M5Unified](https://docs.m5stack.com/en/arduino/m5unified/intro_vscode) — VS Code / PlatformIO のセットアップ（[日本語](https://docs.m5stack.com/ja/arduino/m5unified/intro_vscode)）
- [Release History](https://docs.m5stack.com/en/history) — 新製品の発売履歴（新たに対応したボードや Unit の確認に）
- [M5Stack shop](https://shop.m5stack.com/) — ハードウェアカタログ

## ライブラリ

- [M5Unified](https://github.com/m5stack/M5Unified) ![GitHub stars](https://img.shields.io/github/stars/m5stack/M5Unified?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F29-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/m5stack/M5Unified?style=flat) — ほとんどの M5 コントローラ向け推奨統合ドライバ（LCD、ボタン、タッチ、オーディオ、IMU、電源、RTC）。0.3.0 で全ボードの回転 0 が正立方向に統一され、M5GFX 0.3.0 が必須に。0.3.1 で `M5.Buzzer` と StamP4XHub・CoreMatrix などの新ボード対応を追加（[リリース](https://github.com/m5stack/M5Unified/releases)）
- [M5GFX](https://github.com/m5stack/M5GFX) ![GitHub stars](https://img.shields.io/github/stars/m5stack/M5GFX?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F29-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/m5stack/M5GFX?style=flat) — M5Unified が使うグラフィックスライブラリ（フォント、キャンバス、ディスプレイ、ボード自動判別）
- [LovyanGFX](https://github.com/lovyan03/LovyanGFX) ![GitHub stars](https://img.shields.io/github/stars/lovyan03/LovyanGFX?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F29-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/lovyan03/LovyanGFX?style=flat) — ESP32 / RP2040 / SAMD51 向けの高速な SPI・パラレル・QSPI LCD／電子ペーパー用グラフィックスライブラリ。M5GFX の元になったエンジンで、M5 以外のディスプレイにも便利
- [M5Stack (legacy)](https://github.com/m5stack/M5Stack) ![GitHub stars](https://img.shields.io/github/stars/m5stack/M5Stack?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2023%2F09%2F20-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/m5stack/M5Stack?style=flat) — M5Stack Core / Basic / Gray / Fire 向けクラシック Arduino ライブラリ（公式に非推奨。新規コードは M5Unified + M5GFX を使用）
- [M5UnitUnified](https://github.com/m5stack/M5UnitUnified) ![GitHub stars](https://img.shields.io/github/stars/m5stack/M5UnitUnified?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F12-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/m5stack/M5UnitUnified?style=flat) — Unit シリーズ周辺機器向け統合ドライバ
- [M5Chain](https://github.com/m5stack/M5Chain) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/m5stack/M5Chain?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F08%2F28-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/m5stack/M5Chain?style=flat) — Chain シリーズ（Chain Key、Chain Joystick などの数珠つなぎ拡張デバイス）向け公式 Arduino ライブラリ
- [M5Cardputer](https://github.com/m5stack/M5Cardputer) ![GitHub stars](https://img.shields.io/github/stars/m5stack/M5Cardputer?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F06%2F08-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/m5stack/M5Cardputer?style=flat) — Cardputer / Cardputer-Adv 向けボードライブラリ（キーボード等、M5Unified ベース）
- [StackChan-BSP](https://github.com/m5stack/StackChan-BSP) ![GitHub stars](https://img.shields.io/github/stars/m5stack/StackChan-BSP?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F21-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/m5stack/StackChan-BSP?style=flat) — 公式スタックチャン（StackChan）（CoreS3 ベースのデスクトップロボット）向け Arduino ボードサポートパッケージ（[ドキュメント](https://docs.m5stack.com/en/StackChan)）
- [M5Module-LLM](https://github.com/m5stack/M5Module-LLM) ![GitHub stars](https://img.shields.io/github/stars/m5stack/M5Module-LLM?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F09%2F05-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/m5stack/M5Module-LLM?style=flat) — オフライン AI モジュール Module LLM（M140）用 Arduino ライブラリ（[ドキュメント](https://docs.m5stack.com/en/module/Module-LLM)）
- [m5stack-avatar](https://github.com/stack-chan/m5stack-avatar) ![GitHub stars](https://img.shields.io/github/stars/stack-chan/m5stack-avatar?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2024%2F09%2F13-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/stack-chan/m5stack-avatar?style=flat) — アニメーションするアバター顔ライブラリ（元祖スタックチャンの顔、M5Unified 対応）
- [stackchan-arduino](https://github.com/stack-chan/stackchan-arduino) ![GitHub stars](https://img.shields.io/github/stars/stack-chan/stackchan-arduino?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F07%2F29-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/stack-chan/stackchan-arduino?style=flat) — Arduino フレームワーク向けスタックチャンライブラリ（SCS シリアルサーボを含むサーボ制御、SD 上の YAML による設定）。m5stack-avatar と組み合わせて使用
- [TFT_eSPI](https://github.com/Bodmer/TFT_eSPI) ![GitHub stars](https://img.shields.io/github/stars/Bodmer/TFT_eSPI?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2024%2F03%2F06-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Bodmer/TFT_eSPI?style=flat) — STM32、ESP8266、ESP32、RP2040 向けに最適化された Arduino / PlatformIO TFT ライブラリ
- [ESP8266Audio](https://github.com/earlephilhower/ESP8266Audio) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/earlephilhower/ESP8266Audio?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F16-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/earlephilhower/ESP8266Audio?style=flat) — ESP32 / ESP8266 / Pico で MP3、AAC、FLAC、WAV、MIDI などを再生するライブラリ。M5Unified の MP3・Web ラジオのサンプルで使用（GPL-3.0）
- [arduino-esp32](https://github.com/espressif/arduino-esp32) ![GitHub stars](https://img.shields.io/github/stars/espressif/arduino-esp32?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F19-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/espressif/arduino-esp32?style=flat) — Espressif 公式の ESP32 / S3 / C3 / C5 / C6 / H2 / P4 / S31 向け Arduino コア。M5Stack ボードパッケージの土台。4.0.0（ESP-IDF v6.1.1）はメジャーバージョンアップのため、スケッチ移行前にボードパッケージが使うコア版を確認

## サンプル

- [M5Unified examples](https://github.com/m5stack/M5Unified/tree/master/examples) — Basic / Advanced スケッチ（ディスプレイ、ボタン、タッチ、スピーカー、マイク、IMU、RTC）
- [M5GFX examples](https://github.com/m5stack/M5GFX/tree/master/examples) — グラフィックスデモ
- [M5Stack library examples](https://github.com/m5stack/M5Stack/tree/master/examples) — レガシー Core 向けサンプル（Basics、Modules ほか）
- [lv_m5_emulator](https://github.com/m5stack/lv_m5_emulator) ![GitHub stars](https://img.shields.io/github/stars/m5stack/lv_m5_emulator?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/m5stack/lv_m5_emulator?style=flat) — M5 デバイス向け LVGL（v8 / v9）UI を PlatformIO + M5GFX で PC 上に表示するエミュレータ（Fire、Core2、CoreS3、Dial、Tab5、EEZ Studio 対応）
- [StackChan](https://github.com/m5stack/StackChan) ![GitHub stars](https://img.shields.io/github/stars/m5stack/StackChan?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/m5stack/StackChan?style=flat) — 公式スタックチャンのオープンソース一式（ロボット本体ファームウェア、リモコンファームウェア、iOS/Android アプリ、サーバーのソース）
- [Launcher](https://github.com/bmorcelli/Launcher) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/bmorcelli/Launcher?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F08-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/bmorcelli/Launcher?style=flat) — M5Stack などの ESP32 機器向けファームウェアランチャー。SD カードや OTA（M5Burner／GitHub リンク）からアプリを導入
- [furble](https://github.com/gkoh/furble) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/gkoh/furble?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F08%2F10-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/gkoh/furble?style=flat) — M5StickC シリーズや Core2 をカメラ（富士フイルム、キヤノン、リコー、ニコン、ソニー）の Bluetooth レリーズにする PlatformIO プロジェクト。M5Unified の実用例

## ハードウェアと回路図

- [M5_Hardware](https://github.com/m5stack/M5_Hardware) ![GitHub stars](https://img.shields.io/github/stars/m5stack/M5_Hardware?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/m5stack/M5_Hardware?style=flat) — 現行のオープンハードウェアリポジトリ（PCB 設計、2D/3D 構造ファイル、KiCad シンボル／フットプリント／3D ライブラリ）
- [M5-Schematic](https://github.com/m5stack/M5-Schematic) ![GitHub stars](https://img.shields.io/github/stars/m5stack/M5-Schematic?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/m5stack/M5-Schematic?style=flat) — Core / Module / Unit の回路図（アーカイブ済みだが今も有用）
- [M5 Core Basic schematic (2017)](https://github.com/m5stack/M5-Schematic/blob/master/Core/Basic/M5-Core-Schematic(20171206).pdf) — オリジナル Core/Basic の PDF
- [Basic product docs](https://docs.m5stack.com/en/core/basic) — m5-docs 上のピンマップと現行回路図リンク

## コミュニティ

- [M5Stack Community Forum](https://community.m5stack.com/) — 公式フォーラム（Software 配下に Arduino）
- [日本語フォーラム](https://community.m5stack.com/category/14/%E6%97%A5%E6%9C%AC%E8%AA%9E%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A9%E3%83%A0) — 日本語コミュニティセクション
- [m5stack on GitHub](https://github.com/m5stack) — 公式オーガニゼーションのリポジトリ
- [awesome-m5stack-cardputer](https://github.com/terremoth/awesome-m5stack-cardputer) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/terremoth/awesome-m5stack-cardputer?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/terremoth/awesome-m5stack-cardputer?style=flat) — Cardputer 向けのファームウェア、ライブラリ、アクセサリを集めたコミュニティの awesome リスト

---

## shvyac の awesome リスト

[shvyac](https://github.com/shvyac) が管理しているキュレーションリストの一覧:

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ai-dev-tools?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ai-dev-tools?style=flat&label=%F0%9F%8D%B4)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-AI-Powered-Executive-Dashboards?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-AI-Powered-Executive-Dashboards?style=flat&label=%F0%9F%8D%B4)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ai-tool-for-mechanical-engineering?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ai-tool-for-mechanical-engineering?style=flat&label=%F0%9F%8D%B4)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-audio-softwares?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-audio-softwares?style=flat&label=%F0%9F%8D%B4)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-automotive-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-automotive-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-automotive-todo-mcp?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-automotive-todo-mcp?style=flat&label=%F0%9F%8D%B4)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-azure-ai-dynamics365-security?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-azure-ai-dynamics365-security?style=flat&label=%F0%9F%8D%B4)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ballroom-dance?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ballroom-dance?style=flat&label=%F0%9F%8D%B4)
- [awesome-cad-cae](https://github.com/shvyac/awesome-cad-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-cad-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-cad-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-cms-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-cms-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-dashboards-visualization?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-dashboards-visualization?style=flat&label=%F0%9F%8D%B4)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ghost-artists?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ghost-artists?style=flat&label=%F0%9F%8D%B4)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-hamradio?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-hamradio?style=flat&label=%F0%9F%8D%B4)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-hpc?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-hpc?style=flat&label=%F0%9F%8D%B4)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-iso27001-isms-tools?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-iso27001-isms-tools?style=flat&label=%F0%9F%8D%B4)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-local-llm?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-local-llm?style=flat&label=%F0%9F%8D%B4)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-m5stack-arduino?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-m5stack-arduino?style=flat&label=%F0%9F%8D%B4)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-map-gis?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-map-gis?style=flat&label=%F0%9F%8D%B4)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-mcp-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-mcp-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-meshless-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-meshless-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-online-services?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-online-services?style=flat&label=%F0%9F%8D%B4)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-open-source-solvers?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-open-source-solvers?style=flat&label=%F0%9F%8D%B4)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-osint-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-osint-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-physical-ai-kaizen?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-physical-ai-kaizen?style=flat&label=%F0%9F%8D%B4)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-quantum?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-quantum?style=flat&label=%F0%9F%8D%B4)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-redmine-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-redmine-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-requirements-system-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-requirements-system-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-trading-stock?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-trading-stock?style=flat&label=%F0%9F%8D%B4)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-web-app-design?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-web-app-design?style=flat&label=%F0%9F%8D%B4)
