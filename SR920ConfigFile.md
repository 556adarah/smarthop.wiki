# 設定ファイル

<code><a href="SR920">SR920</a></code> クラスの <code><a href="SR920#load_config">load_config</a></code> メソッドで使用する JSON ファイルの設定項目です。

<details>
<summary>索引（クリックして開閉）</summary>
<div>

- [メンバー](#メンバー)
  - [TX_POWER](#tx_power)
  - [ASYNC_FALLBACK_COUNT](#async_fallback_count)
  - [LED](#led)
  - [DUMMY_SIZE](#dummy_size)
  - [ENABLE_ENCRYPTION](#enable_encryption)
  - [AUTO_START](#auto_start)
  - [MAC_RETRY_COUNT](#mac_retry_count)
  - [NODE_TYPE](#node_type)
  - [PREFERRED_PARENT_NODE](#preferred_parent_node)
  - [DELETE_UNREACHABLE_NEIGHBOR_INFO](#delete_unreachable_neighbor_info)
  - [CHANNEL](#channel)
  - [ENABLE_DATA_ENCRYPTION](#enable_data_encryption)
  - [PAN_ID](#pan_id)
  - [ENCRYPTION_KEY](#encryption_key)
  - [ENABLE_TIME_SYNC](#enable_time_sync)
  - [OPERATION_MODE](#operation_mode)
  - [FIXED_ADDRESSES](#fixed_addresses)
  - [$schema](#schema)
- [設定例](#設定例)
  - [親機（スリープなし）、省電力タイプ、固定アドレス設定あり](#親機スリープなし省電力タイプ固定アドレス設定あり)
  - [子機（スリープあり）、低遅延タイプ](#子機スリープあり低遅延タイプ)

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

#### 例

```json
{
  "TX_POWER": "TX_20mW"
}
```

### ASYNC_FALLBACK_COUNT

非同期通信切替回数を設定します。（v0.1 beta 3 以降）

- データ型: integer
- 最小値: 0
- 最大値: 255
- 初期値: 2

#### 例

```json
{
  "ASYNC_FALLBACK_COUNT": 2
}
```

### LED

LED 設定を指定します。

- データ型: boolean
- 初期値: `false`

#### 例

```json
{
  "LED": false
}
```

### DUMMY_SIZE

UART 通信における Dummy 部サイズを設定します。

- データ型: integer
- 最小値: 0
- 最大値: 1024
- 初期値: 8

#### 例

```json
{
  "DUMMY_SIZE": 8
}
```

### ENABLE_ENCRYPTION

暗号化パケットの中継制御を設定します。（v0.1 beta 3 以降）

- データ型: boolean
- 初期値: `true`

#### 例

```json
{
  "ENABLE_ENCRYPTION": true
}
```

### AUTO_START

NWK 自動スタート設定を指定します。

- データ型: boolean
- 初期値: `false`

#### 例

```json
{
  "AUTO_START": false
}
```

### MAC_RETRY_COUNT

MAC 再送回数を設定します。（v0.1 beta 3 以降）

- データ型: integer
- 最小値: 0
- 最大値: 7
- 初期値: 3

#### 例

```json
{
  "MAC_RETRY_COUNT": 3
}
```

### NODE_TYPE

ノードタイプを設定します。

- データ型: string
- 値: `COORDINATOR`, `ROUTER`, `SLEEP_COORDINATOR`, `SLEEP_ROUTER` のいずれか
- 初期値: `SLEEP_ROUTER`
- 補足: 各設定値が表す内容は <code><a href="Enums#sr920nodetype">SR920NodeType</a></code> 列挙型を参照してください。

#### 例

```json
{
  "NODE_TYPE": "SLEEP_ROUTER"
}
```

### PREFERRED_PARENT_NODE

優先送信先の設定を指定します。（v0.1 beta 3 以降）

- データ型: array
- 値: ショートアドレスを表す 4 桁の 16 進数文字列
- 最大サイズ: 3

#### 例

```json
{
  "PREFERRED_PARENT_NODE": ["0001"]
}
```

### DELETE_UNREACHABLE_NEIGHBOR_INFO

送信失敗時の隣接情報削除を設定します。（v0.1 beta 3 以降）

- データ型: boolean
- 初期値: `false`

#### 例

```json
{
  "DELETE_UNREACHABLE_NEIGHBOR_INFO": false
}
```

### CHANNEL

無線チャネルを設定します。

- データ型: integer
- 最小値: 33
- 最大値: 60
- 初期値: 33

#### 注釈

同一のネットワークに参加するすべての親機と子機で同じ値を設定してください。

#### 例

```json
{
  "CHANNEL": 33
}
```

### ENABLE_DATA_ENCRYPTION

ユーザデータ暗号化を設定します。（v0.1 beta 3 以降）

- データ型: boolean
- 初期値: `true`

#### 例

```json
{
  "ENABLE_DATA_ENCRYPTION": true
}
```

### PAN_ID

PAN ID を設定します。

- データ型: string
- 値: 4 桁の 16 進数文字列
- 初期値: `0001`

#### 注釈

同一のネットワークに参加するすべての親機と子機で同じ値を設定してください。

#### 例

```json
{
  "PAN_ID": "0001"
}
```

### ENCRYPTION_KEY

暗号鍵を設定します。

- データ型: string
- 値: 32 桁の 16 進数文字列
- 初期値: `00000000000000000000000000000001`

#### 注釈

同一のネットワークに参加するすべての親機と子機で同じ値を設定してください。

#### 例

```json
{
  "ENCRYPTION_KEY": "00000000000000000000000000000001"
}
```

### ENABLE_TIME_SYNC

時刻同期設定を指定します。

- データ型: boolean
- 初期値: `false`

#### 注釈

同一のネットワークに参加するすべての親機と子機で同じ値を設定してください。

`true` を指定する場合、<code><a href="#node_type">NODE_TYPE</a></code> および <code><a href="#operation_mode">OPERATION_MODE</a></code> の値に応じた推奨設定値が設定されます。
必ず、<code><a href="#node_type">NODE_TYPE</a></code> および <code><a href="#operation_mode">OPERATION_MODE</a></code> も一緒に指定してください。

#### 例

```json
{
  "NODE_TYPE": "SLEEP_ROUTER",
  "OPERATION_MODE": "POWER_SAVING",
  "ENABLE_TIME_SYNC": true
}
```

```json
{
  "ENABLE_TIME_SYNC": false
}
```

### OPERATION_MODE

SR 無線モジュールの動作タイプの種類（省電力、バランス、低遅延、等）を設定します。

- データ型: string
- 値: `POWER_SAVING`, `BALANCE`, `LOW_LATENCY`, `NON_SLEEP` のいずれか
- 初期値: `LOW_LATENCY`
- 補足: 各設定値が表す内容は <code><a href="Enums#sr920operationmode">SR920OperationMode</a></code> 列挙型を参照してください。

#### 注釈

同一のネットワークに参加するすべての親機と子機で同じ値を設定してください。

必ず、<code><a href="#node_type">NODE_TYPE</a></code> も一緒に指定してください。

#### 例

```json
{
  "NODE_TYPE": "SLEEP_ROUTER",
  "OPERATION_MODE": "POWER_SAVING"
}
```

### FIXED_ADDRESSES

固定アドレス設定を指定します。

- データ型: object
- キー: ショートアドレスを表す 4 桁の 16 進数文字列
- 値: MAC アドレスを表す値に持つ 16 桁の 16 進数文字列

#### 注釈

すでに固定アドレス設定が登録されている場合、指定した設定は追加、あるいは上書きされます。
既存の登録を削除したい場合は、`{}` （空のオブジェクト）を指定するか、<code><a href="SR920">SR920</a></code> クラスの <code><a href="SR920#control_fixed_address">control_fixed_address</a></code> メソッドを使用してください。

<code><a href="#node_type">NODE_TYPE</a></code> が `COORDINATOR` あるいは `SLEEP_COORDINATOR` のときのみ、指定可能です。

#### 例

```json
{
  "NODE_TYPE": "COORDINATOR",
  "FIXED_ADDRESSES": {
    "0010": "0000000000004567",
    "0011": "000000000000CDEF"
  }
}
```

### $schema

JSON スキーマの URL を指定します。
Visual Studio Code 等のエディターで自動補完や入力エラーの検出をしたい場合は指定してください。

- データ型: string
- 値: `http://bit.ly/sr920_config_schema`

#### 例

```json
{
  "$schema": "http://bit.ly/sr920_config_schema"
}
```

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
