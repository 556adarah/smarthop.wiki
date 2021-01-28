# リファレンス

smarthop は沖電気工業製 920MHz 帯マルチホップ無線 SmartHop 無線通信モジュール用の **非公式** Python パッケージです。

<details>
<summary>索引</summary>
<div>

<!-- @import "[TOC]" {cmd="toc" depthFrom=2 depthTo=3 orderedList=false} -->

<!-- code_chunk_output -->

- [smarthop.sr920 パッケージ](#smarthopsr920-パッケージ)
  - [クラス](#クラス)
  - [列挙型](#列挙型)
  - [補足情報](#補足情報)

<!-- /code_chunk_output -->

</div>
</details>

---

## smarthop.sr920 パッケージ

沖電気工業製 SmartHop SR 無線モジュールを制御するためのインターフェイスを提供します。

### クラス

| 名称                         | 概要                                               |
| :--------------------------- | :------------------------------------------------- |
| [SR920](SR920)               | SR 無線モジュール API のラッパークラスを表します。 |
| [SR920Command](SR920Command) | SR 無線モジュール API コマンドを表します。         |

### 列挙型

| 名称                                                               | 概要                                                                                   |
| :----------------------------------------------------------------- | :------------------------------------------------------------------------------------- |
| [SR920CommandId](Enums#sr920commandid)                             | SR 無線モジュール API コマンドの識別子の種類を表します。                               |
| [SR920ConfigId](Enums#sr920configid)                               | SR 無線モジュール設定の識別子の種類を表します。                                        |
| [SR920NetworkMode](Enums#sr920networkmode)                         | NWK スタート要求・応答コマンドで使用される動作モードの種類を表します。                 |
| [SR920NetworkState](Enums#sr920networkstate)                       | NWK 状態変更通知コマンドで使用される状態変化の種類を表します。                         |
| [SR920NodeListType](Enums#sr920nodelisttype)                       | ノード一覧取得要求・応答コマンドで使用される取得対象子機の種類を表します。             |
| [SR920FixedAddressControlMode](Enums#sr920fixedaddresscontrolmode) | 固定アドレス設定要求・応答コマンドで使用される操作の種類を表します。                   |
| [SR920RadioMeasurementMode](Enums#sr920radiomeasurementmode)       | 電波測定要求・応答コマンドで使用される操作の種類を表します。                           |
| [SR920FirmwareUpdateCommandId](Enums#sr920firmwareupdatecommandid) | ファームウェア更新要求・応答コマンドで使用されるサブコマンドの識別子の種類を表します。 |
| [SR920ChannelScanMode](Enums#sr920channelscanmode)                 | チャネルスキャン要求・応答コマンドで使用される操作の種類を表します。                   |
| [SR920TxPower](Enums#sr920txpower)                                 | 送信出力設定の設定値の種類を表します。                                                 |
| [SR920NodeType](Enums#sr920nodetype)                               | ノードタイプ設定の設定値の種類を表します。                                             |
| [SR920OperationMode](Enums#sr920operationmode)                     | SR 無線モジュールの動作タイプの種類（省電力、バランス、低遅延、等）を表します。        |

### 補足情報

- [設定ファイル](SR920ConfigFile)
