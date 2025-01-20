# 今回のテーマ

- グラフ
- 深さ優先探索 (Depth First Search, DFS)

# 用語の説明

![](https://github.com/user-attachments/assets/70054dab-85a7-4295-a5c6-b9e66e7dcf03)

グラフとは、頂点（ノード）を辺で繋いだもの。Unity のアニメーターコントローラーや Visual Scripting もグラフである。

vertex の複数形は vertexes ではなく vertices です。

# 探索とは

例えば、前述のグラフ上で頂点４から頂点３へ移動するルートを求める計算のことを探索という。なお、グラフでは辺に沿って移動可能とし、今回のグラフでは辺は双方向に移動可能とする。

この場合、頂点４から頂点３へ移動するルートは、例えば 4→1→5→3である。

# 深さ優先探索とは

探索アルゴリズムはいろいろあり、状況や条件によってさまざまなアルゴリズムが使われる。それらのうち、もっとも基本的なものは**深さ優先探索** (Depth First Search, DFS) と**幅優先探索** (Breadth First Search) である。今回は前者を扱う。

**深さ優先探索**では、**スタック**と**再起呼び出し**を使うことが特徴的である。

## 基本的な考え方

深さ優先探索は「[右手法](https://www.google.com/search?q=%E5%8F%B3%E6%89%8B%E6%B3%95)（左手法）」で探索を行う。例えば次のグラフで頂点０から頂点３に移動したい時、下図のようにして道を探す。

![](https://github.com/user-attachments/assets/4942347b-0e60-470c-9e89-d4103ef9c2a3)**

これをプログラミングで求めたい時、以下の情報が必要になる。

1. 頂点数
2. スタートする頂点
3. ゴールとなる頂点
4. **隣接情報**

この隣接情報がポイントである。隣接情報（どの頂点とどの頂点がつながっているか）をデータとして保持しておく必要がある。今回は例として隣接行列で保持するが、上のグラフの場合、隣接行列は次のデータになる。

|      | 0     | 1     | 2     | 3     | 4     | 5     | 6     |
| ---- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| 0    | false | true  | false | false | false | false | false |
| 1    | true  | false | true  | false | true  | true  | false |
| 2    | true  | false | false | false | false | true  | false |
| 3    | false | false | false | false | false | true  | false |
| 4    | false | true  | false | false | false | false | false |
| 5    | false | true  | true  | true  | false | false | false |
| 6    | false | false | false | false | false | false | false |

列がある頂点、行が次に移動する頂点とする。例えば、上のグラフでは 0 → 1 にも 1→ 0 にも移動可能なので、[0, 1] と [1, 0] に true を入れている。false は移動できないという意味である。

## プログラミングする場合

