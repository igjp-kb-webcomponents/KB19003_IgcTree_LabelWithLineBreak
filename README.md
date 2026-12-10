# IgcTree – Label の文字列を改行させる方法

Ignite UI for Web Components の `igc-tree-item` のラベルに `<br />` を入れて文字列を改行させ、複数行のラベルをすべて表示するサンプルです。

`igc-tree-item` では、子要素に `slot="label"` を付けた要素を置くと、その要素がラベルとして表示されます。この要素の中に `<br />` を入れると、ラベルの文字列は改行されます。しかし、ラベル部分 (`label` パーツ) には、テーマによって 1 項目分の高さを上限とする `max-height` が指定されています。そのため、そのままでは 2 行目より後ろの行が隠れてしまいます。このサンプルでは、CSS でこの `max-height` を解除して、すべての行を表示します。

詳しい解説は、KB 記事「[IgcTree – Label の文字列を改行させる方法](https://kb.jp.infragistics.com/?p=19003)」を参照してください。

## ポイント

- [index.html](index.html) では、`igc-tree-item` の子要素に `<span slot="label">` を置き、その中に `<br />` を入れてラベルを改行させています。
- [src/style.css](src/style.css) では、`igc-tree-item::part(label)` に `max-height: none` を指定して、ラベル部分の高さの上限を解除しています。ラベル部分は `igc-tree-item` 要素の Shadow DOM の中にあるので、`::part(label)` で指定します。
- 項目全体 (`wrapper` パーツ) の高さには最小値だけが指定されているので、ラベルの行数に合わせて自動的に広がります。1 行だけのラベルの項目は高さが変わらないので、改行を含む項目だけに絞り込む必要はありません。
- 改善前の状態は、1 つ目のコミットで確認できます。2 つ目のコミットが、`max-height` を解除する変更です。

## 実行方法

Node.js (バージョン 18 以降) をインストールした環境で、次のコマンドを実行します。

```powershell
npm ci
npm run dev
```
