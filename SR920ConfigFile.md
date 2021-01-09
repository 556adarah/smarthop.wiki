# 設定ファイル

<code><a href="SR920">SR920</a></code> クラスの <code><a href="SR920#load_config">load_config</a></code> メソッドで使用する JSON ファイルの設定項目です。

<details>
<summary>索引</summary>
<div>

<!-- @import "[TOC]" {cmd="toc" depthFrom=2 depthTo=3 orderedList=false} -->

<!-- code_chunk_output -->

- [メンバー](#メンバー)
  - [TX_POWER](#tx_power)
  - [LED](#led)
  - [DUMMY_SIZE](#dummy_size)
  - [AUTO_START](#auto_start)
  - [NODE_TYPE](#node_type)
  - [CHANNEL](#channel)
  - [PAN_ID](#pan_id)
  - [ENCRYPTION_KEY](#encryption_key)
  - [ENABLE_TIME_SYNC](#enable_time_sync)
  - [OPERATION_MODE](#operation_mode)
  - [FIXED_ADDRESSES](#fixed_addresses)
  - [$schema](#schema)
- [設定例](#設定例)
  - [親機（スリープなし）、省電力タイプ、固定アドレス設定あり](#親機スリープなし-省電力タイプ-固定アドレス設定あり)
  - [子機（スリープあり）、低遅延タイプ](#子機スリープあり-低遅延タイプ)

<!-- /code_chunk_output -->

</div>
</details>

---

## メンバー

### TX_POWER

送信出力を設定します。

- データ型: string
- 値: `TX_1mW`, `TX_20mW`のいずれか
- 初期値: `TX_20mW`
- 補足: 各設定値が表す内容は <code><a href="Enums#sr920txpower">SR920TxPower</a></code> 列挙型を参照してください。

### LED

LED 設定を指定します。

- データ型: boolean
- 初期値: `false`

### DUMMY_SIZE

UART 通信における Dummy 部サイズを設定します。

- データ型: integer
- 最小値: 0
- 最大値: 1024
- 初期値: 8

### AUTO_START

NWK 自動スタート設定を指定します。

- データ型: boolean
- 初期値: `false`

### NODE_TYPE

ノードタイプを設定します。

- データ型: string
- 値: `COORDINATOR`, `ROUTER`, `SLEEP_COORDINATOR`, `SLEEP_ROUTER` のいずれか
- 初期値: `SLEEP_ROUTER`
- 補足: 各設定値が表す内容は <code><a href="Enums#sr920nodetype">SR920NodeType</a></code> 列挙型を参照してください。

### CHANNEL

無線チャネルを設定します。

- データ型: integer
- 最小値: 33
- 最大値: 60
- 初期値: 33

#### 注釈

同一のネットワークに参加するすべての親機と子機で同じ値を設定してください。

### PAN_ID

PAN ID を設定します。

- データ型: string
- 値: 4 桁の 16 進数文字列
- 初期値: `0001`

#### 注釈

同一のネットワークに参加するすべての親機と子機で同じ値を設定してください。

### ENCRYPTION_KEY

暗号鍵を設定します。

- データ型: string
- 値: 32 桁の 16 進数文字列
- 初期値: `00000000000000000000000000000001`

#### 注釈

同一のネットワークに参加するすべての親機と子機で同じ値を設定してください。

### ENABLE_TIME_SYNC

時刻同期設定を指定します。

- データ型: boolean
- 初期値: `false`

#### 注釈

同一のネットワークに参加するすべての親機と子機で同じ値を設定してください。

`true` を指定した場合、<code><a href="#operation_mode">OPERATION_MODE</a></code> の値に応じた推奨設定値が設定されます。
必ず、<code><a href="#operation_mode">OPERATION_MODE</a></code> も一緒に指定してください。

### OPERATION_MODE

SR 無線モジュールの動作タイプの種類（省電力、バランス、低遅延、等）を設定します。

- データ型: string
- 値: `POWER_SAVING`, `BALANCE`, `LOW_LATENCY`, `NON_SLEEP` のいずれか
- 初期値: `LOW_LATENCY`
- 補足: 各設定値が表す内容は <code><a href="Enums#sr920operationmode">SR920OperationMode</a></code> 列挙型を参照してください。

#### 注釈

同一のネットワークに参加するすべての親機と子機で同じ値を設定してください。

### FIXED_ADDRESSES

固定アドレス設定を指定します。

- データ型: object
- キー：ショートアドレスを表す 4 桁の 16 進数文字列
- 値: MAC アドレスを表す値に持つ 16 桁の 16 進数文字列

#### 注釈

すでに固定アドレス設定が登録されている場合、指定した設定は追加、あるいは上書きされます。
既存の登録を削除したい場合は、<code><a href="SR920">SR920</a></code> クラスの <code><a href="SR920#control_fixed_address">control_fixed_address</a></code> メソッドを使用してください。

### $schema

JSON スキーマの URL を指定します。
Visual Studio Code 等のエディターで自動補完や入力エラーの検出をしたい場合は指定してください。

- データ型: string
- 値: `http://bit.ly/sr920_config_schema`

---

## 設定例

### 親機（スリープなし）、省電力タイプ、固定アドレス設定あり

```json
{
  "$schema": "http://bit.ly/sr920_config_schema",
  "NODE_TYPE": "COORDINATOR",
  "PAN_ID": "0123",
  "CHANNEL": 41,
  "TX_POWER": "TX_20mW",
  "ENCRYPTION_KEY": "0123456789ABCDEF0123456789ABCDEF",
  "DUMMY_SIZE": 8,
  "AUTO_START": true,
  "LED": true,
  "ENABLE_TIME_SYNC": true,
  "OPERATION_MODE": "POWER_SAVING",
  "FIXED_ADDRESSES": {
    "0010": "0000000000004567",
    "0011": "000000000000CDEF"
  }
}
```

### 子機（スリープあり）、低遅延タイプ

```json
{
  "$schema": "http://bit.ly/sr920_config_schema",
  "NODE_TYPE": "SLEEP_ROUTER",
  "PAN_ID": "0123",
  "CHANNEL": 41,
  "TX_POWER": "TX_20mW",
  "ENCRYPTION_KEY": "0123456789ABCDEF0123456789ABCDEF",
  "DUMMY_SIZE": 8,
  "AUTO_START": true,
  "LED": true,
  "ENABLE_TIME_SYNC": true,
  "OPERATION_MODE": "LOW_LATENCY"
}
```
