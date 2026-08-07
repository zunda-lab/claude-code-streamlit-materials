# Plotly 使い方の規約

本プロジェクトでの Plotly（ローソク足以外のグラフ）の規約をまとめる。データダッシュボード系のアプリで再利用できる形で書く。ここに書いていないことは CLAUDE.md（プロジェクト共通規約）を優先する。

**バージョン**: 6 系（`pip install "plotly~=6.9"`）— 系列を勝手に変えない

## 1. 用途
- **ローソク足以外のグラフ**（散布図・棒・円・サンバースト・折れ線 等）に使う
- ローソク足チャートは mplfinance を使う（→ @library_playbooks/mplfinance.md）
- `plotly.express`（`px`）を第一選択にする。細かい調整が必要なときのみ `plotly.graph_objects`（`go`）に降りる

## 2. Streamlit への描画
- `st.plotly_chart(fig, width="stretch")` で表示する（`use_container_width=True` は非推奨・→ streamlit.md §5）
  ```python
  # 例：金融ドメインの散布図
  import plotly.express as px
  fig = px.scatter(df, x="marketCap", y="regularMarketChangePercent",
                   size="marketCap", color="industry", hover_name="shortName")
  st.plotly_chart(fig, width="stretch")
  ```

## 3. AppTest の要素アクセス
- `at.get("plotly_chart")` で取る（`at.plotly_chart` という属性は存在しない）
- 要素の存在確認・件数チェックが基本。図の内容までは AppTest から検証しにくい → **図データの構築ロジックは独立関数に切り出し関数レベルでテスト**する

## 4. よく使うグラフパターン
- **散布図** `px.scatter(df, x=..., y=..., size=..., color=..., hover_name=..., hover_data=[...])`
  - 点の大きさは `size=` に数値列を渡す（欠損は事前に埋めるか除外する）
  - グルーピングは `color=` にカテゴリ列を渡す
- **サンバースト** `px.sunburst(df, path=[...], values=..., color=...)`
  - `path` は階層の外→内の順で列名リスト（例：金融ドメイン `["sector", "industry", "symbol"]`）
  - `values` は各葉の大きさに使う数値列
- **ツリーマップ** `px.treemap(df, path=[...], values=..., color=...)`
  - `path` はサンバーストと同じ扱い（階層の外→内）
  - サンバーストとは表現形式（円環／矩形）が異なるだけで、階層構造の可視化用途は共通
- **棒グラフ** `px.bar(df, x=..., y=..., color=..., barmode="group")`
- **折れ線** `px.line(df, x=..., y=..., color=...)`

## 5. レイアウト・体裁
- 図のタイトルは `fig.update_layout(title="...")` で日本語可
- ホバー表示の項目名は Plotly のデフォルト（英語列名）で始める。日本語化が必要になったら `labels={...}` を `px` 呼び出しに渡す（例：金融ドメイン `labels={"marketCap": "時価総額", "industry": "業種"}`）
- 高さは `fig.update_layout(height=600)` などで固定する（Streamlit の縦スクロール抑止に効く）
- 凡例位置は必要になってから調整（デフォルト右上でよい）

## 6. カラー
- 既定のカラーパレットで始める。ブランドカラー指定が必要になってから `color_discrete_sequence=[...]` を追加する

## 7. インタラクションで選択を取る
- `st.plotly_chart` の `on_select` パラメータで選択イベントを取れるが、AppTest では検証しにくい
- 選択ベースの UI はまず作らない。必要なら別途 `st.selectbox` などで代替する
