# teammutsuba-ai.github.io

Team Mutsuba の公開ページ（GitHub Pages）。 https://teammutsuba-ai.github.io/

アプリごとにフォルダを分ける。

| 場所 | 中身 |
|---|---|
| `index.html` | チームのページ（アプリの一覧と連絡先） |
| `cotton-spools/privacy/` | コットンまきまき（Cotton Spools）のプライバシーポリシー。17言語 |

## 直し方

ポリシーの原文は、各ゲームのリポジトリにある。ここのページは、そこから作って写したもの（ここで直接は直さない）。

コットンまきまき: `CottonCollector` のリポジトリで `Store/privacy/言語.md` を直し、`python Tools/build_privacy.py` でページを作り、`Store/privacy/site/` の中身を `cotton-spools/privacy/` に写して push する。

アプリを足す時は、`アプリ名/privacy/` を作り、`index.html` に行を足す。
