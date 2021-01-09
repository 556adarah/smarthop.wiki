# SR920Command クラス

- パッケージ: smarthop.sr920

SR 無線モジュール API コマンドを表します。

```python
class SR920Command:
```

<details>
<summary>索引</summary>
<div>

<!-- @import "[TOC]" {cmd="toc" depthFrom=2 depthTo=3 orderedList=false} -->

<!-- code_chunk_output -->

- [コンストラクター](#コンストラクター)
- [プロパティ](#プロパティ)
  - [command_id](#command_id)
  - [parameters](#parameters)
- [メソッド](#メソッド)
  - [to_bytes](#to_bytes)
  - [parse](#parse)

<!-- /code_chunk_output -->

</div>
</details>

---

## コンストラクター

`SR920Command` クラスの新しいインスタンスを作成します。

```python
    def __init__(self, command_id, parameters=None):
```

#### パラメーター

<dl>
<dt>command_id</dt>
<dd><code><a href="Enums#SR920CommandId">SR920CommandId</code> 列挙型の値。</dd>
<dt>parameters</dt>
<dd>API コマンドのパラメーターを表す <code>dict</code> オブジェクト。パラメーターが存在しない場合は <code>None</code>。</dd>
</dl>

---

## プロパティ

### command_id

API コマンドの識別子を取得します。

```python
    @property
    def command_id(self):
```

### parameters

API コマンドのパラメーターを表す `dict` オブジェクトを取得します。

```python
    @property
    def parameters(self):
```

---

## メソッド

### to_bytes

現在のインスタンスを表す `bytes` オブジェクトに変換します。

```python
    def to_bytes(self):
```

#### 戻り値

現在のインスタンスを表す `bytes` オブジェクト。

### parse

指定された `bytes` オブジェクトを `SR920Command` クラスのインスタンスに変換します。

```python
    @classmethod
    def parse(cls, data):
```

#### パラメーター

<dl>
<dt>data</dt>
<dd>変換する <code>bytes</code> オブジェクト。</dd>
</dl>

#### 戻り値

`SR920Command` クラスのインスタンス。
