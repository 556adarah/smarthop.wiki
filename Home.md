# smarthop

_smarthop_ は[沖電気工業製 920MHz 帯マルチホップ無線 SmartHop 無線通信モジュール](https://www.oki.com/jp/920M/)用の **非公式** Python パッケージです。

<details>
<summary>索引</summary>
<div>

<!-- @import "[TOC]" {cmd="toc" depthFrom=2 depthTo=3 orderedList=false} -->

<!-- code_chunk_output -->

- [インストール方法](#インストール方法)
- [依存関係](#依存関係)
- [クイックスタート](#クイックスタート)
- [参考資料](#参考資料)

<!-- /code_chunk_output -->

</div>
</details>

---

## インストール方法

pip を使用して、GitHub からインストール可能です。

```
$ pip install git+https://github.com/556adarah/smarthop
```

## 依存関係

- Python 3.6 以上
- [pyserial](https://pythonhosted.org/pyserial/) 3.0 以上
- [jsonschema](https://python-jsonschema.readthedocs.io/en/stable/)
- [tqdm](https://tqdm.github.io/)

## クイックスタート

```python
>>> # smarthop.sr920 パッケージのインポート
>>> from smarthop import sr920

>>> # シリアルポートを指定してインスタンス作成
>>> sr = sr920.SR920("/dev/ttyS4")

>>> # JSON ファイルから設定読み込み
>>> sr.load_config("coordinator.json")
True

>>> # 運用開始
>>> sr.start()
True

>>> # ショートアドレス 0002 宛にデータ送信
>>> sr.send_data(b"Hello, world!", destination="0002")
True

>>> # ポートを閉じる
>>> sr.close()

>>> # with 構文も使用可能
>>> with sr920.SR920("/dev/ttyS4") as sr:
...     sr.load_config("coordinator.json")
...     sr.start()
...     sr.send_data(b"Hello, world!", destination="0002")
...
True
True
True
```

smarthop パッケージの詳細は[リファレンス](References)をご確認ください。

## 参考資料

- [SmartHop SR 無線モジュール取扱説明書（V2 対応版）／沖電気工業／2020 年 1 月版](https://www.oki.com/jp/920M/support/#sr-manual)
- [SmartHop SR 無線モジュール API 仕様書（V2 対応版）／沖電気工業／2020 年 6 月版](https://www.oki.com/jp/920M/support/#sr-api)
