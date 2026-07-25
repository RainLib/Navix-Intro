<p align="center">
  <img src="assets/navix-icon.png" alt="NaviX logo" width="112" />
</p>

<h1 align="center">NaviX</h1>

**すべてのアプリ。ひとつのキーボード。** NaviX は macOS 向けのキーボード優先ナビゲーションです。見えている操作に短いラベルを付け、名前で検索し、スクロール領域を選び、必要なら Universal Grid で任意の座標へ移動します。

[English（既定）](README.md) · [简体中文](README.zh-CN.md) · **日本語** · [한국어](README.ko.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [その他の言語](README.md#navix)

## 無料で試す

- Apple silicon / Intel の macOS 13 以降
- カード不要の7日間無料トライアル
- この Mac で最初にオンライン認証した時点から開始
- トライアル後は買い切り

[最新版をダウンロード](https://navix.rainlib.com/download) · [製品サイト](https://navix.rainlib.com)

<p align="center">
  <img src="assets/demos/labels.webp" alt="NaviX Labels demo" width="960" />
</p>

## 最初の操作

1. NaviX を開き、macOS の**アクセシビリティ**と**入力監視**を許可します。
2. 任意のアプリで `⇧⌘Space` を押し、見えている操作にラベルを表示します。
3. ラベルを入力します。`Return` / `Space` で候補を確定し、`Esc` で閉じます。

## 既定のショートカット

| 目的 | ショートカット | 動作 |
| --- | --- | --- |
| ラベル | `⇧⌘Space` | 現在のウインドウの操作にラベルを表示。 |
| 検索 | `⇧⌘F` | 名前から操作を検索。 |
| スクロール | `⇧⌘J` | スクロール領域を選んで操作。 |
| Universal Grid | `⇧⌘K` | 任意の座標へ移動。 |
| アプリホイール | `⇧⌘A` | 固定したアプリを開く／切り替える。 |

### モード内のキー

- **ラベル:** ラベルを入力。`↑` / `↓` または `Control-N` / `Control-P` で候補移動。`Return` / `Space` で確定、`Esc` で終了。
- **検索:** 名前を入力し `Return`。ラベル中は `/` で検索、`Tab` / `Shift-Tab` で画面切替。
- **スクロール:** `H J K L`、`U D`、`gg` / `G`。`Shift` で加速、`Tab` または `1–9/0` で領域切替。
- **グリッド:** 最大3文字で絞り込み。`Backspace` で一段戻り、`Return` / `Space` で中央をクリック。
- **アクション:** ラベル中に `;` を押すと右クリック、ダブルクリック、Command-click などを選択。

ショートカットは設定で変更でき、競合する組み合わせは拒否されます。

## 動作とプライバシー

NaviX は macOS Accessibility を優先し、利用可能な Chromium の表示中コントロールも統合します。Mission Control、Dock、フルスクリーン Space、複数画面にも対応。操作が見つからない場合は Universal Grid が自動で開きます。通常のナビゲーションは Mac 上で処理されます。

[プライバシー](PRIVACY.md) · [セキュリティ](SECURITY.md)

## このリポジトリについて

Navix-Intro には、公開製品情報、ユーザー向け操作説明、Issue テンプレートのみが含まれます。Web サイトのソース、決済、試用・ライセンスサービス、署名コード、認証情報、内部運用資料は、この紹介リポジトリとは別の NaviX プロジェクトリポジトリで管理されます。

## フィードバック

[不具合を報告](https://github.com/RainLib/NaviX-Intro/issues/new?template=bug_report.yml) · [機能を提案](https://github.com/RainLib/NaviX-Intro/issues/new?template=feature_request.yml) · [Issue 一覧](https://github.com/RainLib/NaviX-Intro/issues)

Issue を作成する前に [CONTRIBUTING.md](CONTRIBUTING.md) をお読みください。脆弱性は公開せず、NaviX の[セキュリティポリシー](SECURITY.md)に従ってください。macOS 版はリリース前検証中、Windows 版は開発中です。
