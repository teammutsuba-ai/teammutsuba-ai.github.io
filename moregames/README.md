# ほかのゲーム（アプリの せってい の一覧）

アプリは `https://teammutsuba-ai.github.io/moregames/apps.json` を読んで「ほかのゲーム」に出す。ここを直して push すれば、アプリを出し直さなくても一覧が変わる。

このフォルダは手で直さない。元は `_leader/共通/moregames/apps.tsv`（出すアプリと順番）で、`python -I build_catalog.py` が書く。

apps.json の形（version 1）:
- `apps`: 出す順。`id` はアプリID（自分のアプリは出さない）、`ios` は App Store の Apple ID、`android` は Google Play のアプリID（空なら Android では出さない）、`icon` はこのフォルダからの場所（192px）、`iconRev` はアイコンが変わった時に変わる印、`texts` は言語ごとの `name`（題名）と `desc`（副題）。
