# mplfinance 使い方の規約

本プロジェクトでのローソク足チャート描画（mplfinance）の規約をまとめる。株価チャート系のアプリで再利用できる形で書く。ここに書いていないことは CLAUDE.md（プロジェクト共通規約）を優先する。

**バージョン**: 0.12 系（`pip install mplfinance`）— 系列を勝手に変えない

## 1. 用途
- **ローソク足チャート専用**に使う。それ以外のグラフ（散布図・棒・サンバースト等）は Plotly を使う（→ @library_playbooks/plotly.md）

## 2. Streamlit への描画
- `mpf.plot(..., returnfig=True)` で `(fig, axlist)` を受け取り、`st.pyplot(fig)` で表示する（`mpf.plot(...)` の直接呼び出しでは Streamlit 画面に出ない）
<!-- 改訂意図(2026-07-19): 標準パターンに mav が組み込まれていたため、アプリ仕様にない移動平均線が先取り実装された（移動平均線を出すかはアプリ仕様の領分）。標準パターンは素のローソク足とし、移動平均線は仕様が求めたときだけ §5 の色規約で重ねる形に変更 -->
- 標準の描画パターン（`CANDLE_STYLE` の定義は §5 参照）:
  ```python
  import mplfinance as mpf
  fig, axlist = mpf.plot(
      df,
      type="candle",
      style=CANDLE_STYLE,
      returnfig=True,
  )
  st.pyplot(fig)
  ```
- **移動平均線は標準パターンに含めない**。ユーザーの依頼（仕様）が移動平均線を求めたときだけ `mav=(5, 25, 75)` と `mavcolors=MAV_COLORS`（§5）を追加して重ねる。**求められていない場合は、重ねるかどうかを質問・提案もしない**（仕様にないものを先取りして描かない・聞かない）
- **出来高パネルは既定で非表示**。出来高を見せる用途で明示的に `volume=True` を追加する

## 3. 日本語フォント（豆腐化対策）
- Dev Container 側では `fonts-noto-cjk` を `postCreateCommand` で導入済（`.devcontainer/devcontainer.json`）
<!-- 改訂意図(2026-07-19): plt.rcParams への事前設定は mpf.plot のスタイル適用で font.family がリセットされ効かないことを実測確認（軸ラベルの日本語が DejaVu Sans に戻り豆腐化）。フォント指定は make_mpf_style の rc= に移す -->
- **`plt.rcParams["font.family"]` への事前設定は使わない**。mplfinance は `mpf.plot` のスタイル適用時に `font.family` をリセットするため、描画時に既定フォント（DejaVu Sans）へ戻り日本語が豆腐化する（0.12 系で実測）
- 日本語フォントは **`make_mpf_style` の `rc=` に含めて指定する**（§5 の `CANDLE_STYLE` 定義に集約する）:
  ```python
  CANDLE_STYLE = mpf.make_mpf_style(..., rc={"font.family": "Noto Sans CJK JP"})
  ```
- 凡例・軸ラベルは日本語で書く（「株価」「5日」「25日」「75日」「出来高」等）

## 4. AppTest でのテスト
- `st.pyplot` は AppTest では要素として直接検証しづらい → **チャート描画関数を独立モジュールに切り出し、関数レベルで `fig` の返却をテスト**する
- チャート描画関数はデータ取得を含めない（データは引数で受け取る）。テストは固定の DataFrame を渡して `fig` が返ることを確認する
- Streamlit スクリプト側は「取得したデータを描画関数に渡して `st.pyplot(fig)` する」だけに留める（テストしにくいコードを最小化）

## 5. スタイル（色の選定）
- 株価チャート系のアプリでは、**ローソク足の色は市場慣習に合わせる**:
  - **日本流**: 陽線＝赤 / 陰線＝青（SBI・楽天等の国内証券アプリの標準）
  - **米国流**: 陽線＝緑 / 陰線＝赤（Bloomberg・TradingView 等）
- 本プロジェクトでは **日本流**（陽線＝赤 / 陰線＝青）を採用
- **移動平均線 3本の色 = 5日 オレンジ `#FF9900` / 25日 緑 `#00AA00` / 75日 紫 `#9900CC`**（3色を明確に分けて視認性重視）
<!-- 改訂意図(2026-08-01): mavcolors は日数でなく mav の並び順に先頭から割り当てられるため、一部の線だけ表示すると色がずれる（例: 5日を外すと 25日線がオレンジになる）。日数と色の対応を保つ規約を明文化 -->
- **mav を一部だけ表示するときは、mavcolors も同じ日数の色だけに絞って渡す**（mavcolors は日数ではなく mav の並び順で先頭から割り当てられるため、絞らないと日数と色の対応がずれる）
- スタイル定数は共通モジュール（例: `chart_style.py`）に1箇所で定義し、チャート描画モジュールから import して使う。個別描画で色を直書きしない:
  ```python
  import mplfinance as mpf

  _mc = mpf.make_marketcolors(up="red", down="blue",
                               edge="inherit", wick="inherit", volume="inherit")
  CANDLE_STYLE = mpf.make_mpf_style(marketcolors=_mc, base_mpf_style="default",
                                    rc={"font.family": "Noto Sans CJK JP"})  # 日本語フォント（§3）
  MAV_COLORS = ["#FF9900", "#00AA00", "#9900CC"]  # 5日 / 25日 / 75日
  ```
- 色を変更するときはこの共通モジュールだけ触る

## 6. チャート専用の操作部品（移動平均線の切替・期間）
<!-- 改訂意図(2026-08-01): streamlit.md §8 のサイドバー既定に従うと移動平均線の切替が操作対象のチャートから離れる。系列切替はチャートと一体の対話操作としてチャート直上に置くことを明文化（streamlit.md §8 の例外規定と対） -->
<!-- 改訂意図(2026-08-01 追補): 期間切替も、効き先がそのチャート1枚だけなら同じ扱い（チャート直上）であることをローソク足の具体形として明記 -->
- 移動平均線のオン・オフ切替は、絞り込みフィルタではなく**チャートと一体の対話操作**として、**ローソク足チャートの直上に置く**（サイドバーには置かない — streamlit.md §8 の例外規定）
- **期間切替（3か月・6か月・1年 等）も、効き先がそのチャート 1 枚だけならチャート直上に置く**（サイドバーには置かない。1つの期間切替を複数のグラフで共有する画面だけ、画面スコープの部品としてサイドバーに置く — streamlit.md §8）
- 実装の定石: 移動平均線の切替は `st.columns(本数)` の各列に `st.checkbox(ラベル)` を横並び・期間切替は `st.radio(..., horizontal=True)` を横一列（ラベル・初期状態・本数はアプリ仕様で決める）
