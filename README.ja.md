# Awesome M5Stack Arduino（日本語）

[English README](README.md)

[M5Stack](https://m5stack.com/) デバイスを Arduino（および記載がある場合は PlatformIO）で開発するための厳選リンク集。新規プロジェクトでは **M5Unified + M5GFX** を推奨。クラシックな `M5Stack` ライブラリは公式に非推奨（deprecated）となりましたが、古い Core 向けサンプルとしては引き続き有用です。バッジは GitHub の統計(⭐ スター数・最新リリース日 YYYY/MM/DD・最終コミット)を示し、[shvyac/b](https://github.com/shvyac/b) が毎日更新します。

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

- [M5Unified](https://github.com/m5stack/M5Unified) ![](https://shvyac.github.io/b/m5stack/M5Unified.svg) — ほとんどの M5 コントローラ向け推奨統合ドライバ（LCD、ボタン、タッチ、オーディオ、IMU、電源、RTC）。0.3.0 で全ボードの回転 0 が正立方向に統一され、M5GFX 0.3.0 が必須に。0.3.1 で `M5.Buzzer` と StamP4XHub・CoreMatrix などの新ボード対応を追加。0.3.2（2026年12月）で PaperColor Max・M5Roller72 の暫定対応と CoreP4X の画面タッチボタンを追加（[リリース](https://github.com/m5stack/M5Unified/releases)）
- [M5GFX](https://github.com/m5stack/M5GFX) ![](https://shvyac.github.io/b/m5stack/M5GFX.svg) — M5Unified が使うグラフィックスライブラリ（フォント、キャンバス、ディスプレイ、ボード自動判別）
- [LovyanGFX](https://github.com/lovyan03/LovyanGFX) ![](https://shvyac.github.io/b/lovyan03/LovyanGFX.svg) — ESP32 / RP2040 / SAMD51 向けの高速な SPI・パラレル・QSPI LCD／電子ペーパー用グラフィックスライブラリ。M5GFX の元になったエンジンで、M5 以外のディスプレイにも便利
- [M5Stack (legacy)](https://github.com/m5stack/M5Stack) ![](https://shvyac.github.io/b/m5stack/M5Stack.svg) — M5Stack Core / Basic / Gray / Fire 向けクラシック Arduino ライブラリ（公式に非推奨。新規コードは M5Unified + M5GFX を使用）
- [M5UnitUnified](https://github.com/m5stack/M5UnitUnified) ![](https://shvyac.github.io/b/m5stack/M5UnitUnified.svg) — Unit シリーズ周辺機器向け統合ドライバ
- [M5Chain](https://github.com/m5stack/M5Chain) ![](https://shvyac.github.io/b/m5stack/M5Chain.svg) — Chain シリーズ（Chain Key、Chain Joystick などの数珠つなぎ拡張デバイス）向け公式 Arduino ライブラリ
- [M5Cardputer](https://github.com/m5stack/M5Cardputer) ![](https://shvyac.github.io/b/m5stack/M5Cardputer.svg) — Cardputer / Cardputer-Adv 向けボードライブラリ（キーボード等、M5Unified ベース）
- [M5Dial](https://github.com/m5stack/M5Dial) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/m5stack/M5Dial.svg) — M5Dial（円形タッチディスプレイ＋ロータリーエンコーダ）向けボードライブラリ（M5Unified ベース）
- [M5StamPLC](https://github.com/m5stack/M5StamPLC) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/m5stack/M5StamPLC.svg) — Stamp-S3 ベースの PLC コントローラ StamPLC 向け公式 Arduino ライブラリ
- [StackChan-BSP](https://github.com/m5stack/StackChan-BSP) ![](https://shvyac.github.io/b/m5stack/StackChan-BSP.svg) — 公式スタックチャン（StackChan）（CoreS3 ベースのデスクトップロボット）向け Arduino ボードサポートパッケージ（[ドキュメント](https://docs.m5stack.com/en/StackChan)）
- [M5Module-LLM](https://github.com/m5stack/M5Module-LLM) ![](https://shvyac.github.io/b/m5stack/M5Module-LLM.svg) — オフライン AI モジュール Module LLM（M140）用 Arduino ライブラリ（[ドキュメント](https://docs.m5stack.com/en/module/Module-LLM)）
- [m5stack-avatar](https://github.com/stack-chan/m5stack-avatar) ![](https://shvyac.github.io/b/stack-chan/m5stack-avatar.svg) — アニメーションするアバター顔ライブラリ（元祖スタックチャンの顔、M5Unified 対応）
- [stackchan-arduino](https://github.com/stack-chan/stackchan-arduino) ![](https://shvyac.github.io/b/stack-chan/stackchan-arduino.svg) — Arduino フレームワーク向けスタックチャンライブラリ（SCS シリアルサーボを含むサーボ制御、SD 上の YAML による設定）。m5stack-avatar と組み合わせて使用
- [M5Stack-SD-Updater](https://github.com/tobozo/M5Stack-SD-Updater) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/tobozo/M5Stack-SD-Updater.svg) — microSD カードからアプリを読み込むカスタマイズ可能なメニューシステム（M5Stack、M5Unified、ESP32-Chimera-Core 対応）
- [gob_unifiedButton](https://github.com/GOB52/gob_unifiedButton) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/GOB52/gob_unifiedButton.svg) — CoreS3 / Tough に従来の `M5.BtnX` と同じ感覚で使えるソフトウェアタッチボタンを追加
- [TFT_eSPI](https://github.com/Bodmer/TFT_eSPI) ![](https://shvyac.github.io/b/Bodmer/TFT_eSPI.svg) — STM32、ESP8266、ESP32、RP2040 向けに最適化された Arduino / PlatformIO TFT ライブラリ
- [ESP8266Audio](https://github.com/earlephilhower/ESP8266Audio) ![](https://shvyac.github.io/b/earlephilhower/ESP8266Audio.svg) — ESP32 / ESP8266 / Pico で MP3、AAC、FLAC、WAV、MIDI などを再生するライブラリ。M5Unified の MP3・Web ラジオのサンプルで使用（GPL-3.0）
- [arduino-esp32](https://github.com/espressif/arduino-esp32) ![](https://shvyac.github.io/b/espressif/arduino-esp32.svg) — Espressif 公式の ESP32 / S3 / C3 / C5 / C6 / H2 / P4 / S31 向け Arduino コア。M5Stack ボードパッケージの土台。4.0.0（ESP-IDF v6.1.1）はメジャーバージョンアップのため、スケッチ移行前にボードパッケージが使うコア版を確認

## サンプル

- [M5Unified examples](https://github.com/m5stack/M5Unified/tree/master/examples) — Basic / Advanced スケッチ（ディスプレイ、ボタン、タッチ、スピーカー、マイク、IMU、RTC）
- [M5GFX examples](https://github.com/m5stack/M5GFX/tree/master/examples) — グラフィックスデモ
- [M5Stack library examples](https://github.com/m5stack/M5Stack/tree/master/examples) — レガシー Core 向けサンプル（Basics、Modules ほか）
- [lv_m5_emulator](https://github.com/m5stack/lv_m5_emulator) ![](https://shvyac.github.io/b/m5stack/lv_m5_emulator.svg) — M5 デバイス向け LVGL（v8 / v9）UI を PlatformIO + M5GFX で PC 上に表示するエミュレータ（Fire、Core2、CoreS3、Dial、Tab5、EEZ Studio 対応）
- [StackChan](https://github.com/m5stack/StackChan) ![](https://shvyac.github.io/b/m5stack/StackChan.svg) — 公式スタックチャンのオープンソース一式（ロボット本体ファームウェア、リモコンファームウェア、iOS/Android アプリ、サーバーのソース）
- [Launcher](https://github.com/bmorcelli/Launcher) ![](https://shvyac.github.io/b/bmorcelli/Launcher.svg) — M5Stack などの ESP32 機器向けファームウェアランチャー。SD カードや OTA（M5Burner／GitHub リンク）からアプリを導入
- [furble](https://github.com/gkoh/furble) ![](https://shvyac.github.io/b/gkoh/furble.svg) — M5StickC シリーズや Core2 をカメラ（富士フイルム、キヤノン、リコー、ニコン、ソニー）の Bluetooth レリーズにする PlatformIO プロジェクト。M5Unified の実用例
- [M5Stack_FlipBookSD](https://github.com/GOB52/M5Stack_FlipBookSD) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/GOB52/M5Stack_FlipBookSD.svg) — SD カード上の動画ファイルを元の形式のまま M5Stack でストリーミング再生するアプリ

## ハードウェアと回路図

- [M5_Hardware](https://github.com/m5stack/M5_Hardware) ![](https://shvyac.github.io/b/m5stack/M5_Hardware.svg) — 現行のオープンハードウェアリポジトリ（PCB 設計、2D/3D 構造ファイル、KiCad シンボル／フットプリント／3D ライブラリ）
- [M5-Schematic](https://github.com/m5stack/M5-Schematic) ![](https://shvyac.github.io/b/m5stack/M5-Schematic.svg) — Core / Module / Unit の回路図（アーカイブ済みだが今も有用）
- [M5 Core Basic schematic (2017)](https://github.com/m5stack/M5-Schematic/blob/master/Core/Basic/M5-Core-Schematic(20171206).pdf) — オリジナル Core/Basic の PDF
- [Basic product docs](https://docs.m5stack.com/en/core/basic) — m5-docs 上のピンマップと現行回路図リンク

## コミュニティ

- [M5Stack Community Forum](https://community.m5stack.com/) — 公式フォーラム（Software 配下に Arduino）
- [日本語フォーラム](https://community.m5stack.com/category/14/%E6%97%A5%E6%9C%AC%E8%AA%9E%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A9%E3%83%A0) — 日本語コミュニティセクション
- [m5stack on GitHub](https://github.com/m5stack) — 公式オーガニゼーションのリポジトリ
- [awesome-m5stack-cardputer](https://github.com/terremoth/awesome-m5stack-cardputer) ![](https://shvyac.github.io/b/terremoth/awesome-m5stack-cardputer.svg) — Cardputer 向けのファームウェア、ライブラリ、アクセサリを集めたコミュニティの awesome リスト

---

## shvyac の awesome リスト

[shvyac](https://github.com/shvyac) が管理しているキュレーションリストの一覧:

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
