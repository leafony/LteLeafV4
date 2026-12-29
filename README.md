# LteLeafV4

LeafonyのLTE-Mリーフ（[AC08 LTE-M Mary](https://docs.leafony.com/leaf/communication/ac08/)）をArduinoで使うためのライブラリです。APNへの接続、HTTP(S)・TCP・UDP通信、モデムの電源制御を行えます。

Arduino library for the Leafony LTE-M leaf ([AC08 LTE-M Mary](https://docs.leafony.com/en/leaf/communication/ac08/)): network attach, HTTP(S) / TCP / UDP clients, and modem power control.

## インストール

**Arduino IDE**：このリポジトリをZIPでダウンロードし、スケッチ → ライブラリをインクルード → .ZIP形式のライブラリをインストール... から追加します。

**PlatformIO**：`platformio.ini` に追加します。

```ini
lib_deps =
  https://github.com/Leafony/LteLeafV4
```

## 使い方

スケッチでは `LpwaV4.h` をインクルードします。

```cpp
#include <LpwaV4.h>
```

APN・ユーザー名・パスワードは、各サンプルの `arduino_secrets.h` に自分のSIMの値を設定してください。

## サンプル

| フォルダ | 内容 |
| --- | --- |
| [examples/LPWA](./examples/LPWA) | HTTP GET / POST / PUT / DELETE、TCP、UDP（NTP）、ネットワークスキャン、SIM確認、スリープ |
| [examples/board_test](./examples/board_test) | モデムの動作確認 |
| [examples/misc](./examples/misc) | バッテリ電圧の読み取り |
| [examples/developing](./examples/developing) | 開発中の検証用スケッチ |

リーフの組み立てから通信までの手順は [セルラー通信クイックスタート](https://docs.leafony.com/examples/advanced/stm32-mcu/stm32/lte-m_soracom_1/) を参照してください。

## お問い合わせ

質問や不具合の報告は [Leafony Docsの質問フォーム](https://docs.leafony.com/questions/ask/) からお寄せください。

## ライセンス

[MIT](LICENSE)
