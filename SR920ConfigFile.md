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
  - [PARENT_SELECTION_MODE](#parent_selection_mode)
  - [ENABLE_ENCRYPTION](#enable_encryption)
  - [AUTO_START](#auto_start)
  - [MAC_RETRY_COUNT](#mac_retry_count)
  - [NODE_TYPE](#node_type)
  - [HELLO_INTERVAL](#hello_interval)
  - [RREC_INTERVAL](#rrec_interval)
  - [UPLINK_RETRY](#uplink_retry)
  - [DOWNLINK_RETRY](#downlink_retry)
  - [SLEEP_INTERVAL](#sleep_interval)
  - [PREFERRED_PARENT_NODE](#preferred_parent_node)
  - [DELETE_UNREACHABLE_NEIGHBOR_INFO](#delete_unreachable_neighbor_info)
  - [CHANNEL](#channel)
  - [PAN_ID](#pan_id)
  - [ENCRYPTION_KEY](#encryption_key)
  - [HELLO_REQUEST_INTERVAL](#hello_request_interval)
  - [ROUTE_EXPIRED](#route_expired)
  - [KEY_RENEWAL_INTERVAL](#key_renewal_interval)
  - [TIME_SYNC](#time_sync)
  - [ENABLE_DATA_ENCRYPTION](#enable_data_encryption)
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

### PARENT_SELECTION_MODE

中継親選択モードを設定します。（v0.1 beta 3 以降）

- データ型: string
- 値: `00`（低速）, `01`（高速）のいずれか
- 初期値: `01`

#### 注釈

- 動作タイプ（省電力、バランス、低遅延、スリープなし）による推奨設定値を使用せず、個別に設定値を指定する場合のみ使用します。
- <code><a href="#operation_mode">OPERATION_MODE</a></code> 設定時は指定できません。

#### 例

```json
{
  "PARENT_SELECTION_MODE": "01"
}
```

### ENABLE_ENCRYPTION

暗号化パケットの中継制御を設定します。（v0.1 beta 3 以降）

- データ型: boolean
- 初期値: `true`

#### 注釈

- 同一のネットワークに参加するすべての親機と子機で同じ値を設定してください。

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

### HELLO_INTERVAL

HELLO 送信設定を指定します。（v0.1 beta 3 以降）

- データ型: string
- 値: `00` ～ `7F` の範囲の 16 進数文字列
- 初期値: `30`
- 補足: 各設定値が表す内容は <a href="/556adarah/smarthop/wiki#参考資料">API 仕様書</a> の表 5-2 「HELLO/RREC 送信間隔設定値一覧」を参照してください。

#### 注釈

- 動作タイプ（省電力、バランス、低遅延、スリープなし）による推奨設定値を使用せず、個別に設定値を指定する場合のみ使用します。
- <code><a href="#operation_mode">OPERATION_MODE</a></code> 設定時は指定できません。
- 同一のネットワークに参加するすべての親機と子機で同じ値を設定してください。

#### 例

```json
{
  "HELLO_INTERVAL": "4B"
}
```

### RREC_INTERVAL

RREC 送信設定を指定します。（v0.1 beta 3 以降）

- データ型: string
- 値: `00` ～ `7F` の範囲の 16 進数文字列
- 初期値: `30`
- 補足: 各設定値が表す内容は <a href="/556adarah/smarthop/wiki#参考資料">API 仕様書</a> の表 5-2 「HELLO/RREC 送信間隔設定値一覧」を参照してください。

#### 注釈

- 動作タイプ（省電力、バランス、低遅延、スリープなし）による推奨設定値を使用せず、個別に設定値を指定する場合のみ使用します。
- <code><a href="#operation_mode">OPERATION_MODE</a></code> 設定時は指定できません。
- 同一のネットワークに参加するすべての親機と子機で同じ値を設定してください。

#### 例

```json
{
  "RREC_INTERVAL": "4B"
}
```

### UPLINK_RETRY

上り再送設定を指定します。（v0.1 beta 3 以降）

- データ型: integer
- 最小値: 0
- 最大値: 255
- 初期値: 2

#### 注釈

- 動作タイプ（省電力、バランス、低遅延、スリープなし）による推奨設定値を使用せず、個別に設定値を指定する場合のみ使用します。
- <code><a href="#operation_mode">OPERATION_MODE</a></code> 設定時は指定できません。
- 同一のネットワークに参加するすべての親機と子機で同じ値を設定してください。

#### 例

```json
{
  "UPLINK_RETRY": 2
}
```

### DOWNLINK_RETRY

下り再送設定を指定します。（v0.1 beta 3 以降）

- データ型: integer
- 最小値: 0
- 最大値: 255
- 初期値: 2

#### 注釈

- 動作タイプ（省電力、バランス、低遅延、スリープなし）による推奨設定値を使用せず、個別に設定値を指定する場合のみ使用します。
- <code><a href="#operation_mode">OPERATION_MODE</a></code> 設定時は指定できません。
- 同一のネットワークに参加するすべての親機と子機で同じ値を設定してください。

#### 例

```json
{
  "DOWNLINK_RETRY": 2
}
```

### SLEEP_INTERVAL

省電力周期を設定します。（v0.1 beta 3 以降）

- データ型: integer
- 最小値: 1
- 最大値: 200
- 初期値: 5
- 補足: 単位は 20 ミリ秒です。初期値の 5 は 100 ミリ秒を表します。

#### 注釈

- 動作タイプ（省電力、バランス、低遅延、スリープなし）による推奨設定値を使用せず、個別に設定値を指定する場合のみ使用します。
- <code><a href="#operation_mode">OPERATION_MODE</a></code> 設定時は指定できません。
- 同一のネットワークに参加するすべての親機と子機で同じ値を設定してください。

#### 例

```json
{
  "SLEEP_INTERVAL": 5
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

- 同一のネットワークに参加するすべての親機と子機で同じ値を設定してください。

#### 例

```json
{
  "CHANNEL": 33
}
```

### PAN_ID

PAN ID を設定します。

- データ型: string
- 値: 4 桁の 16 進数文字列
- 初期値: `0001`

#### 注釈

- 同一のネットワークに参加するすべての親機と子機で同じ値を設定してください。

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

- 同一のネットワークに参加するすべての親機と子機で同じ値を設定してください。

#### 例

```json
{
  "ENCRYPTION_KEY": "00000000000000000000000000000001"
}
```

### HELLO_REQUEST_INTERVAL

HELLO 要求設定を指定します。（v0.1 beta 3 以降）

- データ型: integer
- 最小値: 1
- 最大値: 30000
- 初期値: 15

#### 注釈

- 動作タイプ（省電力、バランス、低遅延、スリープなし）による推奨設定値を使用せず、個別に設定値を指定する場合のみ使用します。
- <code><a href="#operation_mode">OPERATION_MODE</a></code> 設定時は指定できません。
- 同一のネットワークに参加するすべての親機と子機で同じ値を設定してください。

#### 例

```json
{
  "HELLO_REQUEST_INTERVAL": 15
}
```

### ROUTE_EXPIRED

経路キャッシュ時間を設定します。（v0.1 beta 3 以降）

- データ型: integer
- 最小値: 0
- 最大値: 4294967295
- 初期値: 2875000

#### 注釈

- 動作タイプ（省電力、バランス、低遅延、スリープなし）による推奨設定値を使用せず、個別に設定値を指定する場合のみ使用します。
- <code><a href="#operation_mode">OPERATION_MODE</a></code> 設定時は指定できません。
- <code><a href="#node_type">NODE_TYPE</a></code> が `COORDINATOR` あるいは `SLEEP_COORDINATOR` のときのみ、指定可能です。

#### 例

```json
{
  "ROUTE_EXPIRED": 2875000
}
```

### KEY_RENEWAL_INTERVAL

鍵更新設定を指定します。（v0.1 beta 3 以降）

- データ型: integer
- 値: 0 あるいは 86400000 ～ 4294967295
- 初期値: 0
- 補足: 単位はミリ秒です。0 は鍵更新を行わないことを表します。

#### 注釈

- <code><a href="#node_type">NODE_TYPE</a></code> が `COORDINATOR` あるいは `SLEEP_COORDINATOR` のときのみ、指定可能です。

#### 例

```json
{
  "ROUTE_EXPIRED": 2875000
}
```

### TIME_SYNC

時刻同期設定を指定します。（v0.1 beta 3 以降）

- データ型: object
- キー、値: 下表を参照

| キー            | 説明                       | データ型 | 値                     | 初期値 |
| :-------------- | :------------------------- | :------- | :--------------------- | -----: |
| interval_unsync | 時刻同期前の同期間隔       | integer  | 0 あるいは 10 ～ 86400 |      0 |
| jitter_unsync   | 時刻同期前のランダムジッタ | integer  | 0 ～ 255               |      0 |
| interval_sync   | 時刻同期後の同期間隔       | integer  | 0 あるいは 10 ～ 86400 |      0 |
| jitter_sync     | 時刻同期後のランダムジッタ | integer  | 0 ～ 255               |      0 |

#### 注釈

- <code><a href="#enable_time_sync">ENABLE_TIME_SYNC</a></code> 設定時は指定できません。
- 時刻同期を行わない場合は、すべてのキーに 0 を指定するか、<code><a href="#enable_time_sync">ENABLE_TIME_SYNC</a></code> に `false` を指定してください。
- 同一のネットワークに参加するすべての親機と子機で同じ値を設定してください。

#### 例

```json
{
  "TIME_SYNC": {
    "interval_unsync": 3600,
    "jitter_unsync": 255,
    "interval_sync": 36000,
    "jitter_sync": 255,
  }
}
```

### ENABLE_DATA_ENCRYPTION

ユーザデータ暗号化を設定します。（v0.1 beta 3 以降）

- データ型: boolean
- 初期値: `true`

#### 注釈

- 同一のネットワークに参加するすべての親機と子機で同じ値を設定してください。

#### 例

```json
{
  "ENABLE_DATA_ENCRYPTION": true
}
```

### ENABLE_TIME_SYNC

時刻同期設定を指定します。

- データ型: boolean
- 初期値: `false`

#### 注釈

- 同一のネットワークに参加するすべての親機と子機で同じ値を設定してください。
- `true` を指定する場合、<code><a href="#node_type">NODE_TYPE</a></code> および <code><a href="#operation_mode">OPERATION_MODE</a></code> の値に応じた推奨設定値が設定されます。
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

SR 無線モジュールの動作タイプの種類（省電力、バランス、低遅延、スリープなし）を設定します。

- データ型: string
- 値: `POWER_SAVING`, `BALANCE`, `LOW_LATENCY`, `NON_SLEEP` のいずれか
- 初期値: `LOW_LATENCY`
- 補足: 各設定値が表す内容は <code><a href="Enums#sr920operationmode">SR920OperationMode</a></code> 列挙型を参照してください。

#### 注釈

- 同一のネットワークに参加するすべての親機と子機で同じ値を設定してください。
- 必ず、<code><a href="#node_type">NODE_TYPE</a></code> も一緒に指定してください。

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

- すでに固定アドレス設定が登録されている場合、指定した設定は追加、あるいは上書きされます。
既存の登録を削除したい場合は、`{}` （空のオブジェクト）を指定するか、<code><a href="SR920">SR920</a></code> クラスの <code><a href="SR920#remove_fixed_address">remove_fixed_address</a></code> メソッドあるいは <code><a href="SR920#reset_fixed_address">reset_fixed_address</a></code> メソッドを使用してください。
- <code><a href="#node_type">NODE_TYPE</a></code> が `COORDINATOR` あるいは `SLEEP_COORDINATOR` のときのみ、指定可能です。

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
