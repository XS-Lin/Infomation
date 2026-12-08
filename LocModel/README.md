# LocModel #

## 公式サイト ##

[LocModel](https://locmodel.com/ja/)

## Home ##

- LocalLLM
  - Home
    - GPU
    - メモリ(GPU不足の場合)
    - ディスク(メモリでも不足の場合の最終手段)
  - おすすめ
    - パスコンがモデルをどの程度利用できるかを確認してからダウンロード可能
      - 快適
      - 動く
      - 遅め
      - 動かない

![LocModel Home](./LocModel_01.png)

## モデル ##

使いたいモデルを選びます。

![LocModel Home](./LocModel_recommend.png)
![LocModel installed](./LocModel_installed.png)

HuggingFaceから自由に入れることもできます。

![LocModel HuggingFace](./LocModel_huggingface_search.png)

## 実行 ##

ローカルでLLMサーバーを起動し、APIの利用できます。例えば、Claude CodeでローカルLLMを利用など。

![LocModel Run](./LocModel_run.png)

## 会話 ##

![LocModel Chart](./LocModel_chart.png)
![LocModel Chart](./LocModel_chart_01.png)

## 画像 ##

![LocModel image](./LocModel_gen_image.png)

## 動画 ##

![LocModel vedio](./LocModel_gen_vedio.png)

## 注意 ##

- LocModelはOSSではない新しい無料ツールで、セキュリティに問題が起こる可能性があります。
  - 利用者数が多くないため、安全性は十分に検証されていません。
  - ツール自体が問題なくても、利用されるライブラリの脆弱性の可能性があり得ます。
  - GGUFファイルにマルウェアが含まれる可能性もあります。
  - エージェントモードもありますが、誤った指示による問題もあり得ます。
