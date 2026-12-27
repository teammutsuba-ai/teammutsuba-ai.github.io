# teammutsuba-ai.github.io

Team Mutsuba の公開ページ（GitHub Pages）。 https://teammutsuba-ai.github.io/

アプリごとにフォルダを分ける。

| 場所 | 中身 |
|---|---|
| `index.html` | チームのページ（アプリの一覧と連絡先） |
| `cotton-spools/privacy/` | いとぐるまの丘（Spinning Wheel Hill）のプライバシーポリシー。17言語 |
| `arrowout/privacy/` | ほしながし（Starlit Arrows）のプライバシーポリシー。17言語 |
| `defrag/privacy/` | 思考整理 - ながめるデフラグ（Mind Defrag）のプライバシーポリシー。17言語 |
| `watersort/privacy/` | 転瓶（Flip & Pour）のプライバシーポリシー。17言語 |
| `tilepair/privacy/` | 和紙の牌（Washi Tiles）のプライバシーポリシー。17言語 |
| `app-ads.txt` | 広告の販売者の申告（AdMob）。ストアに書いた開発者のサイト（このページ）の一番上に置く決まり。チームの AdMob は1つなので、アプリを足しても行は増えない |

## 直し方

ポリシーの原文は、各ゲームのリポジトリにある。ここのページは、そこから作って写したもの（ここで直接は直さない）。

いとぐるまの丘: `CottonCollector` のリポジトリで `Store/privacy/言語.md` を直し、`python Tools/build_privacy.py` でページを作り、`Store/privacy/site/` の中身を `cotton-spools/privacy/` に写して push する。

ほしながし: `arrowout` のリポジトリで `Store/privacy/言語.md` を直し、`python3 Tools/build_privacy.py` でページを作り、`Store/privacy/site/` の中身を `arrowout/privacy/` に写して push する。

アプリを足す時は、`アプリ名/privacy/` を作り、`index.html` に行を足す。

## コミットの名前

このリポジトリは公開なので、コミットの作者は「mutsuba」（team.mutsuba@gmail.com）にする。このフォルダの git の設定に入れてある（`git config user.name` / `user.email`）。別の機械で使う時は、最初に同じ設定を入れる。個人の名前で push しない。

思考整理: `defrag` のリポジトリで `Store/privacy/言語.md` を直し、`python3 Tools/build_privacy.py` でページを作り、`Store/privacy/site/` の中身を `defrag/privacy/` に写して push する。

和紙の牌: `tilepair` のリポジトリで `Store/privacy/言語.md` を直し、`python3 Tools/build_privacy.py` でページを作り、`Store/privacy/site/` の中身を `tilepair/privacy/` に写して push する。
