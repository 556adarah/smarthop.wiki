# 列挙型

smarthop.sr920 パッケージで定義される列挙型の一覧です。

<details>
<summary>索引（クリックして開閉）</summary>
<div>

- [SR920CommandId](#sr920commandid)
- [SR920ConfigId](#sr920configid)
- [SR920NetworkMode](#sr920networkmode)
- [SR920NetworkState](#sr920networkstate)
- [SR920NodeListType](#sr920nodelisttype)
- [SR920FixedAddressControlMode](#sr920fixedaddresscontrolmode)
- [SR920RadioMeasurementMode](#sr920radiomeasurementmode)
- [SR920FirmwareUpdateCommandId](#sr920firmwareupdatecommandid)
- [SR920ChannelScanMode](#sr920channelscanmode)
- [SR920TxPower](#sr920txpower)
- [SR920NodeType](#sr920nodetype)
- [SR920OperationMode](#sr920operationmode)

</div>
</details>

---

## SR920CommandId

SR 無線モジュール API コマンドの識別子の種類を表します。

```python
class SR920CommandId(enum.Enum):
```

### フィールド

| フィールド名                       |   値   | 説明                   |
| :--------------------------------- | :----: | :--------------------- |
| READ_CONFIG_REQUEST                | 0x0780 | 設定取得要求           |
| READ_CONFIG_RESPONSE               | 0x0781 | 設定取得応答           |
| WRITE_CONFIG_REQUEST               | 0x0782 | 設定変更要求           |
| WRITE_CONFIG_RESPONSE              | 0x0783 | 設定変更応答           |
| SAVE_CONFIG_REQUEST                | 0x0784 | 設定保存要求           |
| SAVE_CONFIG_RESPONSE               | 0x0785 | 設定保存応答           |
| RESET_CONFIG_REQUEST               | 0x0786 | 設定リセット要求       |
| RESET_CONFIG_RESPONSE              | 0x0787 | 設定リセット応答       |
| SEND_DATA_REQUEST                  | 0x07A0 | データ送信要求         |
| SEND_DATA_RESPONSE                 | 0x07A1 | データ送信応答         |
| DATA_RECEIVED_NOTIFICATION         | 0x07A2 | データ受信通知         |
| READ_RAM_CONFIG_REQUEST            | 0x07A5 | RAM 値設定取得要求     |
| READ_RAM_CONFIG_RESPONSE           | 0x07A6 | RAM 値設定取得応答     |
| WRITE_RAM_CONFIG_REQUEST           | 0x07A3 | RAM 値設定変更要求     |
| WRITE_RAM_CONFIG_RESPONSE          | 0x07A4 | RAM 値設定変更応答     |
| START_NETWORK_REQUEST              | 0x07A7 | NWK スタート要求       |
| START_NETWORK_RESPONSE             | 0x07A8 | NWK スタート応答       |
| NETWORK_STATE_CHANGED_NOTIFICATION | 0x07A9 | NWK 状態変更通知       |
| RESET_REQUEST                      | 0x07F0 | リセット要求           |
| RESET_RESPONSE                     | 0x07F1 | リセット応答           |
| GET_TIME_REQUEST                   | 0x07F4 | 時刻取得要求           |
| GET_TIME_RESPONSE                  | 0x07F5 | 時刻取得応答           |
| SET_TIME_REQUEST                   | 0x07F2 | 時刻設定要求           |
| SET_TIME_RESPONSE                  | 0x07F3 | 時刻設定応答           |
| GET_VERSION_REQUEST                | 0x07FA | バージョン取得要求     |
| GET_VERSION_RESPONSE               | 0x07FB | バージョン取得応答     |
| GET_NODE_LIST_REQUEST              | 0x0330 | ノード一覧取得要求     |
| GET_NODE_LIST_RESPONSE             | 0x0331 | ノード一覧取得応答     |
| GET_LINK_LIST_REQUEST              | 0x0332 | 下り経路情報取得要求   |
| GET_LINK_LIST_RESPONSE             | 0x0333 | 下り経路情報取得応答   |
| GET_ROUTE_REQUEST                  | 0x0334 | 経路テスト要求         |
| GET_ROUTE_RESPONSE                 | 0x0335 | 経路テスト応答         |
| MEASURE_RTT_REQUEST                | 0x0336 | RTT 測定要求           |
| MEASURE_RTT_RESPONSE               | 0x0337 | RTT 測定要求           |
| GET_NEIGHBOR_INFO_REQUEST          | 0x0338 | 隣接情報取得要求       |
| GET_NEIGHBOR_INFO_RESPONSE         | 0x0339 | 隣接情報取得応答       |
| CONTROL_FIXED_ADDRESS_REQUEST      | 0x0340 | 固定アドレス設定要求   |
| CONTROL_FIXED_ADDRESS_RESPONSE     | 0x0341 | 固定アドレス設定応答   |
| MEASURE_RADIO_STATUS_REQUEST       | 0x0342 | 電波測定要求           |
| MEASURE_RADIO_STATUS_RESPONSE      | 0x0343 | 電波測定応答           |
| UPDATE_FIRMWARE_REQUEST            | 0x0740 | ファーム更新要求       |
| UPDATE_FIRMWARE_RESPONSE           | 0x0741 | ファーム更新応答       |
| GET_MY_NEIGHBOR_INFO_REQUEST       | 0x0744 | 隣接ノード情報取得要求 |
| GET_MY_NEIGHBOR_INFO_RESPONSE      | 0x0745 | 隣接ノード情報取得応答 |
| GET_NETWORK_ADDRESS_REQUEST        | 0x07F6 | NWK アドレス取得要求   |
| GET_NETWORK_ADDRESS_RESPONSE       | 0x07F7 | NWK アドレス設定応答   |
| SCAN_CHANNEL_REQUEST               | 0x0709 | チャネルスキャン要求   |
| SCAN_CHANNEL_RESPONSE              | 0x070A | チャネルスキャン応答   |

---

## SR920ConfigId

SR 無線モジュール設定の識別子の種類を表します。

```python
class SR920ConfigId(enum.Enum):
```

### フィールド

| フィールド名                     |  値   | 説明                             |
| :------------------------------- | :---: | :------------------------------- |
| TX_POWER                         | 0x02  | 送信出力                         |
| MAC_ADDRESS                      | 0x12  | MAC アドレス                     |
| ASYNC_FALLBACK_COUNT             | 0x22  | 非同期通信切替回数               |
| LED                              | 0x30  | LED 設定                         |
| DUMMY_SIZE                       | 0x31  | UART 通信における Dummy 部サイズ |
| PARENT_SELECTION_MODE            | 0xA2  | 中継親選択モード                 |
| ENABLE_ENCRYPTION                | 0xA6  | 暗号化パケットの中継制御         |
| AUTO_START                       | 0xA7  | NWK 自動スタート設定             |
| MAC_RETRY_COUNT                  | 0xA9  | MAC 再送回数                     |
| NODE_TYPE                        | 0xB1  | ノードタイプ                     |
| NETWORK_ADDRESS                  | 0xB2  | NWK アドレス                     |
| HELLO_INTERVAL                   | 0xB3  | HELLO 送信設定                   |
| RREC_INTERVAL                    | 0xB4  | RREC 送信設定                    |
| UPLINK_RETRY                     | 0xB5  | 上り再送設定                     |
| DOWNLINK_RETRY                   | 0xB6  | 下り再送設定                     |
| SLEEP_INTERVAL                   | 0xBB  | 省電力周期                       |
| UPLINK_STATISTICS                | 0xBC  | 上り通信統計情報                 |
| DOWNLINK_STATISTICS              | 0xBD  | 下り通信統計情報                 |
| HELLO_STATISTICS                 | 0xBF  | HELLO 統計情報                   |
| RREC_STATISTICS                  | 0xBE  | RREC 統計情報                    |
| PREFERRED_PARENT_NODE            | 0xC1  | 優先送信先の設定                 |
| DELETE_UNREACHABLE_NEIGHBOR_INFO | 0xC2  | 送信失敗時の隣接情報削除         |
| CHANNEL                          | 0xC5  | 無線チャネル                     |
| PAN_ID                           | 0xC6  | PAN ID                           |
| ENCRYPTION_KEY                   | 0xC7  | 暗号鍵                           |
| HELLO_REQUEST_INTERVAL           | 0xC9  | HELLO 要求設定                   |
| ROUTE_EXPIRED                    | 0xD1  | 経路キャッシュ時間               |
| KEY_RENEWAL_INTERVAL             | 0xD4  | 鍵更新設定                       |
| TIME_SYNC                        | 0xF0  | 時刻同期設定                     |
| ENABLE_DATA_ENCRYPTION           | 0xF3  | ユーザーデータ暗号化             |

---

## SR920NetworkMode

NWK スタート要求・応答コマンドで使用される動作モードの種類を表します。

```python
class SR920NetworkMode(enum.Enum):
```

### フィールド

| フィールド名       |  値   | 説明                       |
| :----------------- | :---: | :------------------------- |
| START_NETWORK      | 0x04  | NWK スタート               |
| START_CHANNEL_SCAN | 0x0A  | チャネルスキャンモード開始 |
| STOP_CHANNEL_SCAN  | 0x0B  | チャネルスキャンモード終了 |

---

## SR920NetworkState

NWK 状態変更通知コマンドで使用される状態変化の種類を表します。

```python
class SR920NetworkState(enum.Enum):
```

### フィールド

| フィールド名       |  値   | 説明                         |
| :----------------- | :---: | :--------------------------- |
| ADDRESS_CHANGED    | 0x00  | アドレス通知                 |
| MODULE_INITIALIZED | 0x02  | ネットワーク機能の初期化完了 |
| NODE_CONNECTED     | 0x03  | ネットワークへの子機参加     |
| NODE_DISCONNECTED  | 0x04  | ネットワークからの子機離脱   |

---

## SR920NodeListType

ノード一覧取得要求・応答コマンドで使用される取得対象子機の種類を表します。

```python
class SR920NodeListType(enum.Enum):
```

### フィールド

| フィールド名    |  値   | 説明                                                   |
| :-------------- | :---: | :----------------------------------------------------- |
| FIXED_ADDRESS   | 0x00  | ショートアドレスが固定的に割り当てられている子機の一覧 |
| DYNAMIC_ADDRESS | 0x01  | ショートアドレスが動的に割り当てられている子機の一覧   |
| CONNECTED       | 0x02  | 現在、無線ネットワークに参加している子機の一覧         |

---

## SR920FixedAddressControlMode

固定アドレス設定要求・応答コマンドで使用される操作の種類を表します。

```python
class SR920FixedAddressControlMode(enum.Enum):
```

### フィールド

| フィールド名 |  値   | 説明                                           |
| :----------- | :---: | :--------------------------------------------- |
| ADD          | 0x01  | 登録                                           |
| REMOVE       | 0x02  | 削除                                           |
| SAVE         | 0x03  | 保存 1（固定アドレステーブルの保存）           |
| IMPORT       | 0x04  | 保存 2（動的アドレステーブルからのインポート） |

---

## SR920RadioMeasurementMode

電波測定要求・応答コマンドで使用される操作の種類を表します。
（v0.1 beta 2 以降）

```python
class SR920RadioMeasurementMode(enum.Enum):
```

### フィールド

| フィールド名  |  値   | 説明                           |
| :------------ | :---: | :----------------------------- |
| START_SEND    | 0x01  | 基点ノードへの電波測定開始     |
| START_RECEIVE | 0x02  | 終点ノードへの電波測定開始     |
| RESULT        | 0x03  | 基点・終点ノードからの結果収集 |
| ABORT         | 0x04  | 基点ノードへの電波測定中止     |

---

## SR920FirmwareUpdateCommandId

ファームウェア更新要求・応答コマンドで使用されるサブコマンドの識別子の種類を表します。
（v0.1 beta 2 以降）

```python
class SR920FirmwareUpdateCommandId(enum.Enum):
```

### フィールド

| フィールド名 |  値   | 説明                         |
| :----------- | :---: | :--------------------------- |
| START        | 0x02  | 更新開始                     |
| WRITE        | 0x03  | ファームウェアデータ書き込み |
| CHECK        | 0x04  | 書き込み結果確認             |
| RESET        | 0x05  | 再起動                       |
| GET_VERSION  | 0x06  | バージョン取得               |

---

## SR920ChannelScanMode

チャネルスキャン要求・応答コマンドで使用される操作の種類を表します。
（v0.1 beta 2 以降）

```python
class SR920ChannelScanMode(enum.Enum):
```

### フィールド

| フィールド名 |  値   | 説明         |
| :----------- | :---: | :----------- |
| START        | 0x00  | スキャン開始 |
| STOP         | 0x01  | スキャン停止 |

---

## SR920TxPower

```python
class SR920TxPower(enum.Enum):
```

送信出力設定の設定値の種類を表します。

### フィールド

| フィールド名 |  値   | 説明 |
| :----------- | :---: | :--- |
| TX_1mW       | 0x01  | 1mW  |
| TX_20mW      | 0x02  | 20mW |

---

## SR920NodeType

ノードタイプ設定の設定値の種類を表します。

```python
class SR920NodeType(enum.Enum):
```

### フィールド

| フィールド名      |  値   | 説明                 |
| :---------------- | :---: | :------------------- |
| COORDINATOR       | 0x00  | 親機（スリープなし） |
| ROUTER            | 0x02  | 子機（スリープなし） |
| SLEEP_COORDINATOR | 0x04  | 親機（スリープあり） |
| SLEEP_ROUTER      | 0x03  | 子機（スリープあり） |

### メソッド

#### is_coordinator

ノードタイプが親機の場合は `True`、そうでない場合は `False` を返します。

```python
    def is_coordinator(self):
```

#### is_router

ノードタイプが子機の場合は `True`、そうでない場合は `False` を返します。

```python
    def is_router(self):
```

---

## SR920OperationMode

SR 無線モジュールの動作タイプの種類（省電力、バランス、低遅延、等）を表します。

```python
class SR920OperationMode(enum.Enum):
```

### フィールド

| フィールド名 |  値   | 説明         |
| :----------- | :---: | :----------- |
| POWER_SAVING | 0x01  | 省電力       |
| BALANCE      | 0x02  | バランス     |
| LOW_LATENCY  | 0x03  | 低遅延       |
| NON_SLEEP    | 0x04  | スリープなし |
