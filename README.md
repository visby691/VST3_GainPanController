# GainPanController

<img src="docs/GainPanController.gif" alt="GainPanController Demo" height="500">

C++ / JUCE と WebView UI を用いて開発した、オーディオ信号の **Gain（音量）** と **Pan（左右定位）** を制御する VST3 プラグインです。

オーディオプラグイン開発の最初のステップとして、DSP 処理とモダンな WebView UI の連携構成を検証する目的で制作しました。

## 主な機能

- **Gain**: オーディオ信号の出力音量を調整
- **Pan**: ステレオ信号の左右定位（バランス）を調整
- **WebView UI**: JUCE の WebView 連携を用いたシンプルで視認性の高い操作画面

## 技術スタック

- **DSP / Backend**: C++, JUCE
- **UI / Frontend**: WebView UI（HTML / CSS / JavaScript / TypeScript）
- **Plugin Format**: VST3
- **動作確認環境**: Windows 11 / Cubase 12 Artist

## 開発の背景・参考資料

個人開発での音響信号処理プラグイン制作の土台として、[traP の JUCE プラグイン開発記事](https://trap.jp/post/2307/)を参考に基本構造を実装し、WebView UI 連携へ発展させたプロトタイプです。

## インストール（手動配置）

ビルドした `GainPanController.vst3` を、OS の VST3 プラグインフォルダに配置して DAW から再スキャンしてください。

- **Windows**: `C:\Program Files\Common Files\VST3\`
