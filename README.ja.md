<div align="center">

# Clipboard Image Overlay

[English](README.md) | **日本語**

コピーした画像をホットキー 1 つで OBS の配信画面に表示するプラグインです。<br>
表示した画像は数秒後に自動で非表示になります。<br>
雑談配信で「これ見て」と画像を見せたいときに、保存の手間なく使えます。

作者: けもやま(けもだんご)

<!-- 画像: 動作の GIF(docs/images/demo.gif)。画像を置いたら、次の行のコメントの記号を消す -->
<!-- <img src="docs/images/demo.gif" width="720" alt="コピーした画像をホットキーで表示し、自動で非表示にする様子"> -->

### **[最新版のダウンロード](https://github.com/KMOdan5/clipboard-image-overlay/releases/latest)**

Windows は `clipboard-image-overlay-(版)-windows-x64-installer.exe`(インストーラー)

</div>

## できること

| 📋 コピーしてすぐ表示 | ⏱️ 時間が経つと自動で非表示 | 🗂️ 表示履歴から再表示 |
|---|---|---|
| 画像をコピーしてホットキーを押すだけで、簡単に配信画面に表示できます。 | 時間が経過するとフェードアウトして非表示になります。消し忘れの心配はありません。 | 過去に表示した画像の一覧から選ぶことで再表示できます。 |

<details open>
<summary>詳細</summary>

- 大きい画像は画面からはみ出さないように自動縮小します
- 表示できる画像の例
  - ブラウザやチャットアプリでコピーした画像
  - `Win + Shift + S` のスクリーンショット
  - ペイントツールの選択範囲(透過あり)
  - エクスプローラーでコピーした画像ファイル(GIF はアニメーションも再生)
- 一時停止ホットキーを押すと、表示したままにできます
- 画像を増やして、複数の画像を同時に表示できます
- 表示履歴のドックでは、サムネイルを見ながら表示・一時停止・非表示などを操作できます
- 表示時間の途中でも別の画像へ切り替えできます
- 切り替え効果(フェードなど)は、OBS 標準機能の表示/非表示トランジションで変更できます

</details>

## 正式版までのロードマップ

<!-- 画像: ロードマップの絵(docs/images/roadmap.png)。文字を入れない絵だけの画像で、日本語と英語の README で共有する。画像を置いたら、次の行のコメントの記号を消す -->
<!-- <p align="center"><img src="docs/images/roadmap.png" width="720" alt="正式版までのロードマップ"></p> -->

| 公開時期 | 版 | 内容 |
|---|---|---|
| 2026 年 10 月 | 0.1(beta) | ベータテスト(知り合いとの動作テスト)。基本機能と環境ごとの動作確認 |
| 2026 年 11 月 | 0.2(beta) | 公開ベータテスト。履歴ドックとインストーラーの追加 |
| 2026 年 11 月 | 0.3(beta) | 公開ベータテストの改善。表示できない理由のお知らせ・スタジオモードへの対応・インストーラーでの OBS の版の確認 |
| 2026 年 11 月末 | 1.0(正式版) | 複数の画像の同時表示・表示履歴のドックでの操作・別キャンバス(縦型配信)への対応・画像ソースの一覧と削除 |

## 動作環境

- Windows 10 / 11
- OBS Studio 31.1.1 以降
- 動作保証の対象外: macOS・Linux など Windows 以外の OS

## インストールと使い方

最新版は[リリース](https://github.com/KMOdan5/clipboard-image-overlay/releases/latest)からダウンロードできます。正式な配布場所はここだけです。初めて使う方は[かんたんスタート](docs/quickstart/ja.md)を、詳しい使い方は[マニュアル](docs/manual/ja.md)をご覧ください。

## ご利用について

- 個人・法人を問わず、収益化している配信を含めて無料で利用できます。
- クレジット表記は不要です。気に入っていただけたら、配信や SNS で紹介してもらえるとうれしいです。
- 開発を応援していただける場合は、[GitHub Sponsors](https://github.com/sponsors/KMOdan5) または [BOOTH](https://gelazy.booth.pm/) からのご支援をお願いします。
  - いただいたご支援は、配信ツールの開発に使わせていただきます。
- 表示する画像の権利(著作権など)は、利用者の責任で確認してください。
- プラグインの改変・再配布は、GPL-2.0 に従ってください。

## プライバシーポリシー

- このプラグインはインターネットに接続せず、画像を外部に送信することはありません。
- 表示した画像はご利用のパソコン内のプラグイン用フォルダにだけ保存します。
- システム開発の補助として AI を利用していますが、プラグインに AI の機能はなく学習に利用することもありません。

## 不具合・ご要望

[不具合・ご要望フォーム](https://docs.google.com/forms/d/e/1FAIpQLSeOoU9HNzkLZx70GtSAoAbp-y8T491vJsohMwMT1NJjwKI_xA/viewform?usp=pp_url&entry.11414643=Clipboard+Image+Overlay)からお知らせください。GitHub をお使いの方は [Issues](https://github.com/KMOdan5/clipboard-image-overlay/issues/new/choose) からも報告できます。セキュリティに関わる問題は [SECURITY.md](SECURITY.md) の方法で報告してください。

## コード署名ポリシー

Windows 用のファイルへのコード署名は、利用者が増えた段階で SignPath Foundation に申請する予定です。

<details>
<summary>署名の方針と作者</summary>

署名が始まるまで配布しているファイルには署名がありません。

- 署名するのはこのリポジトリのソースから GitHub Actions で作ったファイルだけです。
- 署名はリリースのたびに作者が中身を確かめて承認してから行います。
- ソースの変更はすべて PR を通して取り込みます。作者のアカウントは多要素認証で守り、リリースのタグは作者だけが作れるよう保護しています。

**作者と役割**

- 作成・レビュー・承認: [KMOdan5](https://github.com/KMOdan5)
  - 要件と設計を決め、すべての変更をレビューします。レビューではセキュリティの確認とリファクタも行います。
- コードの一部は AI(Claude)を補助に使って書いています。AI が書いたコードも作者がレビューしてから取り込みます。

プライバシーについては[プライバシーポリシー](#プライバシーポリシー)を、セキュリティに関わる問題の報告は [SECURITY.md](SECURITY.md) をご覧ください。

</details>

## 謝辞

動作テストにご協力いただいた皆様。ありがとうございました！

音無ユウト, [かったん](https://www.youtube.com/channel/UC7JkaWTpr8dekND5vdNyuPw), [cuezaku](https://www.twitch.tv/cuezaku), [コーラサワー](https://youtube.com/@colasour-halars), [爽葉ことと](https://x.com/sayahakototo_vt), [成乃リツ](https://www.youtube.com/@seino_ritsu), [ちゃんたけ](https://x.com/chantakegame), [月尾](https://www.youtube.com/@TsukioProductions), [諸越 狐](https://x.com/morokoshi_kon), りっつん(順不同)<br>
SNS での拡散や口コミで広めてくださった皆様<br>
ご利用いただいた匿名ユーザーの皆様

## ライセンス

GPL-2.0
