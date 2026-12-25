# きがけっと KIGAKETTO

[English](README.md) | [日本語](README.ja.md)

**気が利く道具を、ポケットに。**

「きがけっと」は、「気が利く」＋「ポケット」の造語ブランドです。
大規模サービスではなく、困った瞬間にさっと取り出して1画面で終わる、
小さくて特徴的な道具を用途別にまとめたプロジェクト群です。

全プロジェクトともアカウント不要・オフライン前提・MITライセンスです。

## プロジェクト一覧

| プロジェクト | 対象 | 道具数 | 形式 |
| --- | --- | --- | --- |
| [きがけっと みはり](https://github.com/kigaketto/mihari) | Windows常駐ガード集 | 10 | Python / tkinter |
| [きがけっと ととのえ](https://github.com/kigaketto/totonoe) | ファイル道具箱 | 8 | Python CLI |
| [きがけっと つどい](https://github.com/kigaketto/tsudoi) | Discord・配信・創作道具箱 | 10 | オフラインHTML |
| [きがけっと ひび](https://github.com/kigaketto/hibi) | Android生活道具箱 | 10 | Androidアプリ（APK） |
| [きがけっと うらかた](https://github.com/kigaketto/urakata) | 開発・運用道具箱 | 10 | Python CLI |

合計48道具です。各プロジェクトの最新版は、それぞれの
[Releases](https://github.com/orgs/kigaketto/repositories) からどうぞ。

## 設計の約束

- **事故の直前に効く** — 普段は目立たず、困る瞬間にだけ前に出る
- **値を残さない** — 秘密情報らしきものはマスクし、ログにも保存しない
- **戻せる** — 設定を変える前に元の状態を保存し、解除で確実に戻す
- **オフライン前提** — アカウントも外部通信も、原則として要らない

## ライセンス

MIT License（各プロジェクトのLICENSEを参照）
