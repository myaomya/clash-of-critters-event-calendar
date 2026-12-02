# Clash of Critters Event Calendar | イベント・新キャラ カレンダー（モンスターサバイバル）

非公式ファンサイト。イベントローテーションカレンダー、おすすめ進化、課金パック Value % 一覧を1ページにまとめた静的サイトです。

## 公開サイト

**https://myaomya.github.io/clash-of-critters-event-calendar/**

## 公開方法（GitHub Pages）

1. GitHub で新しいリポジトリを作成する（例: `monster-survival-calendar`）。
2. このフォルダの中身（`index.html` / `README.md` / `BUILD_NOTES.md` / `.nojekyll` / `robots.txt` / `sitemap.xml`）をリポジトリ直下にアップロードする。
3. リポジトリの Settings → Pages で、Source を「Deploy from a branch」、Branch を `main` / `(root)` に設定する。
4. 数分後に `https://<ユーザー名>.github.io/<リポジトリ名>/` で公開される。

ファイルは `index.html` 1つで完結しています（画像だけ外部サイトを参照）。サーバーへのアップロードでもそのまま動きます。

## データの更新方法

### 新キャラ（NEW_CHARACTERS）

`index.html` 内の `<script>` 先頭にある `NEW_CHARACTERS` 配列を編集します。実装日ごとに1行追加するだけです。

```js
const NEW_CHARACTERS = [
  { date: "2026-12-02", name: null, icon: null },
  // 名前が判明したら:
  { date: "2026-12-16", name: { ja: "○○", en: "○○", ru: null, zh: null }, icon: "https://..." }
];
```

- `name: null` の間は「名前未判明」と表示されます。
- 新キャラの実装日は隔週水曜 18:00 JST 頃。NEW マーカー自体は日付計算で自動表示されるので、名前が分からない間は何もしなくてOKです。

### パックデータ

同じく `index.html` 内の `PACKS`（116件）と `NEW_TATARI_PACKS`（6件）の配列がデータです。

形式: `[名前, タイプ, 価格USD, 価格Gems, Value%, Pinballs, Wishboxes, Tatari Capsules, Delicate Bento, Deluxe Bento, Glitter Fruit, Pills, Scan Capsules, Other Contents, Notes]`

新しいパックが増えたら、同じ形式で1行追加してください。Value % はサイト内の「Value % の計算方法」の式で計算できます。

## 広告タグの入れ方

`index.html` 内に2か所、広告枠が用意されています。

- `<!-- AD SLOT 1 ... -->` の下の `<div class="ad-slot" id="ad-slot-1"></div>`
- `<!-- AD SLOT 2 ... -->` の下の `<div class="ad-slot" id="ad-slot-2"></div>`

各 `div` の中に、広告ネットワーク（Google AdSense、忍者AdMax など）のタグをそのまま貼るだけで表示されます。

## 仕様メモ

- カレンダーの日付・ローテーションはすべて計算式で生成されるため、月送りで未来の月も表示できます。
- JST/UTC 切替は時刻表示（9:00 JST = 0:00 UTC、18:00 JST = 9:00 UTC）だけに効き、カレンダーの日付は動きません。
- 言語は 日本語 / English / Русский / 中文。ロシア語のキャラ名は出典がないため日本語名のまま表示します。
