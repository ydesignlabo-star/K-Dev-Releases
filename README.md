# K-Dev Releases

K-Dev製品の正式配布専用リポジトリです。開発リポジトリ、内部仕様書、開発資料は含みません。

## MA Cross Touch Break Alert v1.000

MAクロス、MAタッチ、終値によるMAブレイクを通知する、MT4・MT5対応インジケーターです。

- Release tag: `ma-000-v1.000`
- MT4 Version: `1.000`
- MT5 Version: `1.000`
- MT5版を機能・パラメーター仕様の正本とします
- MT4版は21入力、MT5版は39入力です
- XMTrading、Titan FX、Exness、HFMのMetaTrader環境で検証済みです

検証済みという記録は、各ブローカーによる公認、推奨、保証、共同開発を意味しません。また、すべての環境での動作、投資成果、利益、勝率を保証するものではありません。

## Release assets

正式Releaseには次の4ファイルを掲載します。

| Platform | Source | Compiled |
| --- | --- | --- |
| MT4 | `MA_Cross_Touch_Break_Alert.mq4` | `MA_Cross_Touch_Break_Alert.ex4` |
| MT5 | `MA_Cross_Touch_Break_Alert.mq5` | `MA_Cross_Touch_Break_Alert.ex5` |

ソースファイルは対応するMetaEditorで確認・コンパイルできます。通常利用では、MT4はEX4を`MQL4/Indicators`へ、MT5はEX5を`MQL5/Indicators`へ配置してください。

ダウンロード前に、Release本文のSHA-256と[利用条件](TERMS.md)を確認してください。
