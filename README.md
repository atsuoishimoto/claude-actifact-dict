# 日英ひとこと翻訳

英語は日本語に、日本語は英語に翻訳する Claude アーティファクトです。

- 複数行の文字列を入力して翻訳できます。
- 貼り付けた画像の文字を読み取って翻訳します。
- 直近10件の翻訳を履歴に残し、押すともう一度表示します。履歴は利用者ごとに保存されます。

## 公開ページ

<https://claude.ai/artifact/5ieHBZmqC4Tk4Hd3hzybie>

このリポジトリの `index.html` は、公開版 `1797646372-f4d1` を取得したものです。

## 動作条件

翻訳と履歴の保存には、Claude がアーティファクトに提供する機能を使います。そのため、`index.html` を単体でブラウザーで開いても翻訳はできません。Claude のアプリか claude.ai で公開ページを開いてください。

## 再公開に必要な設定

アーティファクトとして公開し直すときは、次の設定が必要です。

- contract: `0.2.111`
- capabilities:

```json
{
  "sample": { "images": true },
  "db": {},
  "user": {}
}
```

| capability | 用途 |
| --- | --- |
| `sample` | 翻訳と、画像の文字の読み取り |
| `db` | 履歴の保存 |
| `user` | 利用者ごとの履歴の保存先の決定 |

## ライセンス

Copyright (C) 2026 atsuoishimoto

このプログラムはフリーソフトウェアです。Free Software Foundation が発行する GNU General Public License のバージョン3、またはそれ以降の任意のバージョンの条件に従って、再配布や改変ができます。

このプログラムは有用であることを願って配布されますが、いかなる保証もありません。詳しくは [LICENSE](LICENSE) を参照してください。

SPDX-License-Identifier: GPL-3.0-or-later
