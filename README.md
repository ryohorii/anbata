# AnBata — Japanese/English mixed IME for Windows

> [!CAUTION]
> **🚧 このリポジトリは開発初期段階 (pre-alpha) で、まだ公開版ではありません。**
>
> **⚠️ Do not install or use yet — no functional changes compared to upstream have landed.**
>
> AnBata は 2026-04-18 に [fkunn1326/azookey-Windows](https://github.com/fkunn1326/azookey-Windows)（MIT License）をフォークしたプロジェクトで、**計画中の追加機能はまだ一つも実装されていません**。現時点で master のコードは upstream と bit-identical です。
>
> 通常の IME として azooKey-Windows を使用したい方は、本家リポジトリの [Release](https://github.com/fkunn1326/azookey-Windows/releases) からインストールしてください。

## AnBata で計画中の追加機能

本家 azooKey-Windows に以下 5 つを追加することが目標です:

1. **英語キーボード対応** — 英語KB で IME トグル可能に（現状は半角/全角キー必須）
2. **ATOK 風キー操作** — Ctrl+H/N/P/M、F6–F10 等
3. **日英混在テキストのリアルタイム変換** — 例: `kyouhaWindowsを` → `今日はWindowsを`
4. **`$$...$$` 数式パススルー** — LaTeX 数式を半角 ASCII で認識
5. **Markdown 記法パススルー** — `**`、`` ` ``、`#` 等

命名の由来：azooKey（小豆）のテーマを継承しつつ、**餡（和）＋バター（洋）** で和洋折衷——追加機能の中核である「日英混在変換」を象徴する。

## 現在の進捗

| Phase | 内容 | 状態 |
|---|---|---|
| 0–2 | 環境構築・フォーク作成・無改造ビルド実証 | ✅ 完了 |
| 3 | 要望① 英語 KB IME トグル | 🔄 着手予定 |
| 4–11 | 要望②〜⑥ 実装・配布 | ⏳ 未着手 |

## クレジット

- 原著作: © 2026 fkunn1326 — [azooKey-Windows](https://github.com/fkunn1326/azookey-Windows) (MIT License)
- 変換エンジン: [AzooKeyKanaKanjiConverter](https://github.com/azooKey/AzooKeyKanaKanjiConverter) © Miwa Keita (MIT License)
- AnBata 自体も MIT License で配布されます（[LICENSE](LICENSE)）。

