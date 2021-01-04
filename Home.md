# smarthop

*smarthop*は[沖電気工業製920MHz帯マルチホップ無線SmartHop無線通信モジュール](https://www.oki.com/jp/920M/)用の**非公式**Pythonパッケージです。

## インストール方法

pipを使用して、GitHubからインストール可能です。

```bash
$ pip install git+https://github.com/556adarah/smarthop
```

## 依存関係

* Python 3.6以上
* [pyserial](https://pythonhosted.org/pyserial/) 3.0以上
* [jsonschema](https://python-jsonschema.readthedocs.io/en/stable/)

## クイックスタート

```python
>>> # モジュールのインポート
>>> from smarthop import sr920

>>> # シリアルポートを指定してインスタンス作成
>>> sr = sr920.SR920("/dev/ttyS4")

>>> # JSONファイルから設定読み込み
>>> sr.load_config("coordinator.json")
True

>>> # 運用開始
>>> sr.start()
True

>>> # ショートアドレス0002宛にデータ送信
>>> sr.send_data(b"Hello, world!", destination="0002")
True

>>> # ポートを閉じる
>>> sr.close()

>>> # with構文も使用可能
>>> with sr920.SR920("/dev/ttyS4") as sr:
...   sr.load_config("coordinator.json")
...   sr.start()
...   sr.send_data(b"Hello, world!", destination="0002")
...
True
True
True
```

## 参考資料

* [SmartHop SR無線モジュール取扱説明書（V2対応版）](https://www.oki.com/jp/920M/support/#sr-manual)／沖電気工業／2020年1月版
* [SmartHop SR無線モジュールAPI仕様書（V2対応版）](https://www.oki.com/jp/920M/support/#sr-api)／沖電気工業／2020年6月版
