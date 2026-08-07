# yfinance 使い方の規約

本プロジェクトで yfinance を使うときの規約集。株価分析系のアプリで再利用できる形で書く（個別アプリの機能仕様は SPEC.md 側に置く）。ここに書いていないことは CLAUDE.md（プロジェクト共通規約）を優先する。

**バージョン**: 1.5 系（`pip install "yfinance~=1.5"`）— 系列を勝手に変えない

## 1. 銘柄一覧の取得（yf.screen）
- yfinance 1.5.1 の `yf.screen` は **`region=` などの kwarg を受け付けない**。地域指定を含むすべての条件は `EquityQuery` に載せて渡す:
  ```python
  from yfinance import EquityQuery
  jp_query = EquityQuery("EQ", ["region", "jp"])  # region の値は小文字（"jp"）
  result = yf.screen(jp_query, size=250, offset=0)
  ```
- **1回あたり最大 250 件**（`size=300` 以上は `Yahoo limits query size to 250, reduce size.` エラー）。全件（日本市場は約 3,800 銘柄）を取るには `offset` を 250 刻みで進めるページングが必須:
  ```python
  quotes = []
  offset = 0
  while True:
      result = yf.screen(jp_query, size=250, offset=offset)
      page = result.get("quotes", [])
      if not page:
          break
      quotes.extend(page)
      offset += 250
  ```
- 返却データに **`sector` / `industry` は含まれない**（別エンドポイントにしかない・§4）
- 一覧型画面で頻用する主なフィールド:
  - `symbol` / `longName`（銘柄名を日本語化して表示する場合は §11）
  - `regularMarketPrice`（現在値）
  - `regularMarketChange`（前日比・円）／ `regularMarketChangePercent`（前日比・%）
  - `marketCap`（時価総額）

### 一覧の欠損行の扱い

`yf.screen()` は一部の銘柄で `regularMarketPrice` / `marketCap` などが欠損値（`None` / `NaN`）で返ることがある（上場休止中・取引停止中・新規上場直後 等）。この場合の扱い:

- **行自体は残す**（除外しない）。ユーザーが「この銘柄はデータ取得できなかった」と認識できるようにする
- 欠損した値のセルだけ **`"-"` で表示する**（`None` / `NaN` のまま出さない）
- `symbol` / `longName`（銘柄コード・銘柄名）は取得できていれば表示する（別 CSV 由来の場合は通常残る）
- 数値列で欠損があると Streamlit のソート・数値フォーマットが崩れるので、**表示直前に `"-"` に置換する**（内部データ構造上は欠損のまま持ち、絞込・並び替え用のロジックでは欠損として扱う）

## 2. セクター・業種の英和対応
- yfinance の Sector API は **11 分類**、Industry API は **145 分類**（すべて英語キー・yfinance の API 仕様）
- 画面表示を和名にする場合はキー↔和名の対応表を持って lookup する:
  - セクター: `reference_data/sector_mapping.csv` — 列 `key, en, ja`
  - 業種: `reference_data/industry_mapping.csv` — 列 `sector, key, en, ja`
- yfinance キーは内部識別子として保持し、画面には和名だけ出す構成が自然
- **注意**: 業種キーの一部に **エムダッシュ `—`（U+2014）** を含む（例: `beverages—brewers` / `banks—regional` / `software—application` / `utilities—regulated-electric`）。ハイフン `-` ではないので実装時に文字コードに注意

### `.info` の業種・セクター系キーの和訳

`.info` は 6 つの関連キーを返す。詳細画面で表示するときは**和訳を必ず通す**（yfinance 生値の英語をそのまま出さない）:

| .info キー | 例（英語生値） | lookup 経路 | 和名 |
|---|---|---|---|
| `industryKey` | `packaged-foods` | `industry_mapping.csv` の `key` 列 → `ja` 列 | `食品加工` |
| `industry` | `Packaged Foods` | `industry_mapping.csv` の `en` 列 → `ja` 列 | `食品加工` |
| `industryDisp` | `Packaged Foods` | 同上（industry と同値になることが多い） | `食品加工` |
| `sectorKey` | `consumer-defensive` | `sector_mapping.csv` の `key` 列 → `ja` 列 | `生活必需品` |
| `sector` | `Consumer Defensive` | `sector_mapping.csv` の `en` 列 → `ja` 列 | `生活必需品` |
| `sectorDisp` | `Consumer Defensive` | 同上 | `生活必需品` |

- lookup 関数は `data_source.py` などに集約する（重複ロジックを画面側に散らさない）
- lookup に失敗した場合（マッピング未収録）は**英語生値をそのまま表示**（削らない）＋ 保守側にマッピング追記を促すログを出す

## 3. セクター・業種での絞り込み
<!-- 改訂意図(2026-07-19): EQ 値の表記を実測で訂正。yfinance 1.5.1 のバリデーションは表示形（"Technology"）のみ受理し、小文字ハイフンキー（"technology"）は ValueError になる（従前の記載は逆だった）。業種（industry）も EQ 対応フィールドであることを実測確認し追記 -->
- セクター絞り込みも `EquityQuery` に載せる。region 指定を併用する場合は **`AND` で複合条件**にする（`yf.screen` に `region=` kwarg は渡せない・§1）:
  ```python
  from yfinance import EquityQuery
  query = EquityQuery("AND", [
      EquityQuery("EQ", ["region", "jp"]),
      EquityQuery("EQ", ["sector", "Technology"]),
  ])
  result = yf.screen(query, size=250, offset=0)  # ページングは §1 と同様
  ```
- **セクター値は表示形（先頭大文字の英語名）**（`sector_mapping.csv` の `en` 列。例: `Technology`・`Consumer Defensive`）を使う。`technology` のような小文字ハイフンキーは 1.5.1 のバリデーションで `ValueError: Invalid EQ value` になる
- **業種（industry）も EQ 対応フィールド**。値は同じく表示形（`industry_mapping.csv` の `en` 列。例: `Semiconductors`）を使う
- EQ で使えるフィールドは `region` / `exchange` / `sector` / `industry` / `peer_group` の5つ（yfinance 1.5.1 実測）
- キャッシュキーには絞り込み条件（セクターキー・キーワード・時価総額範囲 等）を含める
- 絞り込みなしの場合は region 単独の EquityQuery を渡す（§1 参照）

## 4. セクター・業種単位の集計データ取得（業種別可視化の元データ）
<!-- 改訂意図(2026-07-20): 旧記述「Sector / Industry オブジェクトを元データにする」は誤り。top_companies は米国中心のグローバル代表銘柄のみを返し（region 指定不可・1.5.1 実測）、指標列も持たないため、region で絞った市場の可視化には使えない。実測で確立した業種別 screen クエリ方式に全面書き換え -->

業種別の分布や構成を可視化するとき（散布図・サンバースト・ツリーマップ等）の元データは、**業種ごとの screen クエリ**で集める:

1. 業種一覧はセクター→業種の対応表（`reference_data/industry_mapping.csv` の `sector` 列で絞る）から取る（API 呼び出し不要）
2. 業種ごとに `EquityQuery("AND", [<region 条件>, <industry 条件>])` で `yf.screen` する（§3 の複合条件。1業種はほぼ1ページに収まるため、呼び出し回数はセクター内の業種数程度で済む）
   - **業種をまたぐループは、エラー・0件の業種をスキップして必ず最後の業種まで続行する**（1業種の失敗で残りの業種の取得を打ち切らない）。§1 のページング（空ページで break）は同一クエリ内のページ送りの話であり、業種ループには適用しない
   - 0件・取得失敗の業種は可視化の対象から除外する（空のグラフ枠を出さない）
3. quotes には可視化で頻用する指標が含まれる（1.5.1 実測）: `marketCap`（時価総額）/ `fiftyTwoWeekChangePercent`（1年変化率・**既に%値**）/ `dividendYield`（**既に%値**・§6）/ `averageDailyVolume3Month`（3か月平均出来高）等。銘柄と業種の対応づけはクエリ自体で決まる（`.info` の参照は不要）
4. セクター単位でキャッシュする（§7。初回は業種数分の呼び出しで数秒→2回目以降即時）

**使わない方式**:
- `yf.Sector(...).top_companies` / `yf.Industry(...).top_companies` — 返るのは米国中心のグローバル代表銘柄のみで、指標列（時価総額・利回り等）も持たない（1.5.1 実測）。region で絞った市場の銘柄を対象にする用途では使えない（日本株を対象とした場合は特に、対象銘柄がほぼ含まれない）
- 銘柄ごとに `Ticker.info` を叩いて集計する方式 — 数百銘柄規模でもレートリミット対策の間隔（§9）を挟むと初回表示が数分になる。一覧・集計用途では件数規模を問わず**採用しない**
- `yf.Sector(...).industries` は業種一覧の取得には使えるが（name / market weight 程度）、銘柄・指標は上記の screen 方式で取る

## 5. 個別銘柄の詳細情報取得（.info）
- `yf.Ticker("<コード>.T").info` で企業情報を1回取得する（`.T` は東京市場のサフィックス。他市場は各国のサフィックスに置き換え）
- 詳細表示型の画面で拾う項目は原則 `.info` から取れる（現在値・時価総額・PER・配当利回り・事業概要 等）
- 具体的な項目選定はアプリ仕様（起点プロンプト や `docs/SPEC.md`）で決める。playbook では規定しない
- キーの和名・解説は `reference_data/data_field_catalog.csv` の `ja` 列・`description` 列を使う
<!-- 改訂意図(2026-07-19): interval="1d" の直書きは playbook が足種（WHAT）を先取りしていた。足種・期間はアプリ仕様の領分なので HOW（.history を使う・info とは別呼び出し）だけに戻す -->
- 株価履歴（チャート用）は `.history(period=..., interval=...)` を使う。`info` とは別呼び出し（§10）。足種（`interval`）と期間（`period`）は**アプリ仕様で決める**（playbook では規定しない）

### ticker.info の項目を並べるときの原則

- 部品選択は streamlit.md §2 の**部品選択マトリクス**に従う（値の型で機械的に決める）
- 表示するフィールドは `reference_data/data_field_catalog.csv` の `category` 列でグルーピングして並べる（会社概要／株価・取引データ／評価指標／等が自然な塊）
- 数値 KPI（時価総額・PER・PBR・配当利回り・現在値 等）は `st.metric` を `st.columns(3〜4)` で並べて密度を上げる
- タイトル（企業名等）は §11 の日本語化ルールを適用してから `st.title` / `st.header` に渡す
- 比較意義のあるペア（現在値と前日終値 等）を並べるときは片方に `delta=<差分>` を付けると変動が直感的（`delta` は最重要指標1つに絞る — streamlit.md §2.2）
- 各グループは `st.divider()` で視覚的に区切る
- 具体的なフィールドリスト・列数・並び順は SPEC.md 側で確定させる
- 詳細画面レイアウトの全体構成（KPI 上部配置・グルーピング・長文の直接表示 等）は streamlit.md §11 を参照

<!-- 改訂意図(2026-07-19): 「全項目表示」方針の撤回に伴い旧ポリシー節を整理。今後も使うキー選定・前日比計算・欠損/特殊型の扱いだけを残した -->
### 現在値・前日終値のキー選定（詳細画面で「株価」を表示するときの定番）

- 現在値: `currentPrice` を第一選択・空なら `regularMarketPrice` にフォールバック
- 前日終値: `previousClose` を第一選択・空なら `regularMarketPreviousClose` にフォールバック
- 前日比: **「現在値 - 前日終値」を自前計算する**（`regularMarketChange` は前営業日基準ではない値のことがあるため使わない）
- ETF / REIT 等で `currentPrice` が `None` を返すことがあるためフォールバックは必須

### `.info` の欠損・特殊な型の扱い

- 値が `None` / `NaN` / キー欠落の項目は、**項目自体は画面に残し値欄に「-」を出す**（項目の存在を隠さない）
- 値が dict / list 型のキー（`companyOfficers` / `executiveTeam` / `corporateActions` 等）はそのまま `st.metric` に渡さない。表示が必要な場合は `st.dataframe` / `st.json` 等の適切な部品で表示する

## 6. `dividendYield` の扱い（重要）
- **yfinance 1.5+ では `dividendYield` は既にパーセント値（例: `3.54`）を返す**
- `×100` は不要。そのまま `%` 表記で表示する
- 過去のバージョン（1.4 系以前）は小数返し（`0.0354`）だったので、古いサンプルコードの `×100` を鵜呑みにしない

## 7. キャッシュ設計
- 外部データ取得は必ず `@st.cache_data(ttl=<秒>)` を付ける（TTL は **900 秒 = 15 分** を出発点にすると株価系ダッシュボードで実用的）
- キャッシュキーには**取得種別ごとの動的パラメータ**を含める:
  - 一覧型（スクリーニング）: 絞り込み条件（sector / keyword / 時価総額範囲 等）
  - 詳細型（個別銘柄）: 銘柄コード
  - 履歴型（時系列）: 銘柄コード + 期間（3mo / 6mo / 1y 等）

## 8. データ取得の分離（AppTest 対策）
- yfinance を呼び出す関数は **`data_source.py` などの専用モジュールに集約**する
- 画面コード（`app.py`）から直接 `yf.*` を呼ばない
- テストは `data_source.py` の関数をモックに差し替えて実施する（AppTest はスクリプトを独自の名前空間で実行するため、この分離がないとモックが効かない）
- **取得失敗時の返却規約**: `data_source.py` の取得関数は、失敗時（存在しない銘柄・通信エラー・空データ）に**例外を投げず `None`（一覧なら空リスト）を返す**。呼び出し側（画面コード）は `None` を受け取ったら `st.warning("詳細情報を取得できませんでした")` 等でメッセージを出し、その他の画面要素はそのまま残す（画面全体を壊さない）

## 9. レートリミット対策
- yfinance は Yahoo Finance の非公式ラッパー。大量・高速リクエストで `YFRateLimitError: Too Many Requests`（429）が発生する
- 複数銘柄を続けて叩くときはリクエスト間に `time.sleep(1)` 程度を入れる
- 複数銘柄一括取得は `yf.Ticker` を個別に呼ぶより `yf.download()` の方が安全
- 2025年2月・5月に大規模障害の実績あり。エラー時は `pip install --upgrade yfinance` で更新も試す

## 10. データ項目リファレンス

yfinance で取得できるデータ項目の和名・解説カタログは `reference_data/data_field_catalog.csv` を正本とする（外部の Qiita URL を参照しなくて良い）。

- 列: `category, sub_category, key, ja, description`
- カテゴリの内訳: 株価・取引データ / 企業基本情報 / 株式アクション / 財務三表（損益計算書・貸借対照表・キャッシュフロー）/ アナリスト・評価情報 / 株主情報 / イベント・カレンダー / ニュース / オプション取引 / その他
- プログラムから読む例: `pd.read_csv("reference_data/data_field_catalog.csv")` → `key` で lookup し `ja`（画面ラベル）・`description`（ツールチップ）を取得

### 補足: `.history()` 呼び出しパラメータ（CSV に含めない構造仕様）

- `period`: `1d` / `5d` / `1mo` / `3mo` / `6mo` / `1y` / `2y` / `5y` / `10y` / `ytd` / `max`
- `interval`: `1m` / `5m` / `15m` / `30m` / `1h` / `1d` / `1wk` / `1mo`
- 取得できるカラム: `Open`（始値）/ `High`（高値）/ `Low`（安値）/ `Close`（終値）/ `Volume`（出来高）
- **interval による取得可能期間の制限:**
  - `1m` → 過去7日分のみ
  - `2m`〜`90m` → 過去60日分のみ
  - `1h` → 過去730日分のみ
  - `1d` 以上 → 制限なし（`max` 指定可）

### 出典
- 上流: https://qiita.com/zundalab/items/3b806c1fb3303956fd7b（このアプリでは参照不要）

## 11. 銘柄名の日本語化（日本株の場合）

日本株を扱うアプリでは**銘柄名は日本語表示をデフォルトとする**（英語名のまま出さない）。

- 銘柄名は `reference_data/stock_names.csv` の `name_ja` 列を lookup して表示する（yfinance の英名はそのまま表示しない）
- 該当 `code` が CSV に無い場合は、yfinance の **`longName`**（英名の正式名称）にフォールバックする（`shortName` ではなく `longName` を使う）
- screen 結果には `longName` / `shortName` の両方が含まれるため、追加 API 呼び出しは不要
- **表示時に全角英数字・全角空白を半角に変換する**（JPX 登録名や yfinance の longName は全角文字を含むことがある。例: `ＡＢＣ株式会社２０２４` → `ABC株式会社2024`、`Ｖｅｒｉｔａｓ　Ｉｎ　Ｓｉｌｉｃｏ` → `Veritas In Silico`）
  - 対象: 全角英字（Ａ-Ｚ / ａ-ｚ）・全角数字（０-９）・全角空白（U+3000）のみ。**記号・カナ・漢字は変換しない**（「（株）」「＆」等はそのまま維持）
  - フォールバックした `longName`（英字が全角なことは稀ではない）にも同関数を通す
  - 実装:
    ```python
    def to_hankaku_alnum(s: str) -> str:
        """全角英数字・全角空白を半角に変換する（記号は変換しない）。"""
        return s.translate(str.maketrans(
            "０１２３４５６７８９"
            "ＡＢＣＤＥＦＧＨＩＪＫＬＭＮＯＰＱＲＳＴＵＶＷＸＹＺ"
            "ａｂｃｄｅｆｇｈｉｊｋｌｍｎｏｐｑｒｓｔｕｖｗｘｙｚ"
            "　",  # 全角空白
            "0123456789"
            "ABCDEFGHIJKLMNOPQRSTUVWXYZ"
            "abcdefghijklmnopqrstuvwxyz"
            " "  # 半角空白
        ))
    ```
  - `load_stock_names()` の中で変換済み値を dict に格納する（毎回変換しない）
  - yfinance の `longName` / `shortName` を表示する箇所でも同関数を通す（.info の英名フォールバック時）
- CSV 列: `code, name_ja`
  - `code` は**文字列**（4桁数字 `7203` / 4桁英数字 `130A` / 5桁 `50765`（種類株式）等が混在）
  - `name_ja` は JPX 登録の日本語名を全角英数字含みでそのまま保持する（変換は表示側の責務・元データは触らない）
- **コード形式の分類（JPX 銘柄コード協議会 https://www.jpx.co.jp/sicc/code-pr/ 準拠）**:
  - **4桁数字** `7203`（トヨタ）等 = 通常株式（従来）
  - **4桁英数字** `130A`（ヴェリタスインシリコ）等 = 通常株式（2024年以降・数字枯渇対応で新規上場に付与）
  - **5桁** `50765` 等 = 種類株式（優先株・社債型種類株式など特殊クラス）
- 「通常株式」を対象にするアプリでは、**一覧・分析・集計など銘柄を扱うすべての画面**で **4桁コード（数字・英数字の両方）** を対象、**5桁は除外**するのがデフォルト（画面ごとに対象範囲を変えない）
- 証券コードの先頭1文字による分類（千の位で絞る等）は、4桁英数字も含めて**先頭1文字（数字）で振り分ける**（例: `130A` → 1000番台 / `7203` → 7000番台）
- 読み込み方針: 起動時に1度だけ dict 化して保持する（`name_ja` は上記 `to_hankaku_alnum()` で変換済み値を格納）
  ```python
  @st.cache_data(ttl=86400)
  def load_stock_names() -> dict[str, str]:
      import pandas as pd
      df = pd.read_csv("reference_data/stock_names.csv", dtype={"code": str})
      return {code: to_hankaku_alnum(name) for code, name in zip(df["code"], df["name_ja"])}
  ```
- yfinance の返却 `symbol` は末尾 `.T`（例: `"7203.T"`）付き。lookup 前に `.T` を剥がす:
  ```python
  def to_ja_name(symbol: str, fallback: str) -> str:
      code = symbol.removesuffix(".T")
      return load_stock_names().get(code, fallback)
  ```
- `reference_data/stock_names.csv` の更新はプロジェクト保守側で JPX 公式 Excel を月次で反映する（アプリコードは触らない）
- 出典: JPX「東証上場銘柄一覧」 https://www.jpx.co.jp/markets/statistics-equities/misc/01.html

## 12. 数値・金額の表示フォーマット（日本株アプリの場合）

日本株アプリでは、日本の証券アプリ（SBI・楽天等）の慣習に合わせて次のフォーマットをデフォルトとする（米国株アプリ等では別のロケール規約を採用してよい）。

| 項目 | 表示例 | ルール |
|---|---|---|
| 株価 | `1,234円` | 円・3桁区切り |
| 前日比 | `+15円 (+1.2%)` | **変化額と変化率を併記**（プラスは `+` 明示・色付けは下記） |
| 時価総額 | `2.1兆円` / `3,500億円` | 兆円/億円の日本語単位で可読性優先 |

**前日比の色付け**（日本流ローソク色 [→ mplfinance.md §5] と揃える）:

- **プラス＝赤 / マイナス＝青 / ゼロ＝黒** で表示する（Streamlit の delta 既定「プラス緑・マイナス赤」ではない）
- 色付けを効かせるのは **詳細画面のみ**（1件を大きく見せる場所）とする。**一覧セルには色付けしない**:
  - 一覧は `st.data_editor` の Checkbox 選択列を含む（streamlit.md §1）ため `pandas.Styler` が効かない
  - 色付け欲しさに `st.dataframe`＋selectbox に切り替えるのは **NG**（大量プルダウンで銘柄選択は streamlit.md §1 で禁止）
  - 一覧では `+/-` サインで方向を伝えるだけで十分（`+15円 (+1.2%)` / `-10円 (-0.22%)` のプレーンテキスト）
- **詳細画面での実装**:
  - `st.metric` の delta は `delta_color="inverse"` でも「マイナス青」にはできない（Streamlit の仕様）
  - delta を使わず、value 側に色付き markdown で表現する:
    ```python
    st.markdown(
        "<span style='color:red'>+15円 (+1.2%)</span>",
        unsafe_allow_html=True,
    )
    ```
- `formatters.py` には **`format_change_html(diff, pct) -> str`**（`<span>` 付き・詳細画面用）と **`format_change(diff, pct) -> str`**（プレーン・一覧用）の2種を用意して使い分ける

**時価総額の閾値**:
- 1兆円以上 → `X.X兆円`（小数第1位まで）
- 1億円以上 → `X,XXX億円`（3桁区切り整数）
- それ未満 → `X,XXX,XXX円`（3桁区切り整数）

**実装方針**:
- フォーマッタは共通モジュール（例: `formatters.py`）に集約する — `format_price(v) -> str` / `format_change(diff, pct) -> str` / `format_market_cap(v) -> str`
- 画面コード（`app.py`・詳細ページ等）から必ずこの関数を経由して表示する。個別に `f"{v:,}円"` を書き散らさない
- `st.metric` に渡す値もフォーマッタ経由の文字列を渡す（`st.metric` は文字列も受け付ける）
- `None` / `NaN` は `"-"` にフォールバックする（yfinance は欠損を返すことがある）

### 詳細画面での型ベース整形ルール

`.info` の項目を機械的に整形するための型別ルール（`formatters.py` に集約する）:

| 値の性質（判定基準） | フォーマット | 例 |
|---|---|---|
| 大きな数値（1万以上の整数） | 3桁区切り | `35779500` → `35,779,500` |
| 比率系（キー名に `Ratio` / `Margin` / `Percent` / `Yield` / `Growth` を含む 0〜1 の小数） | %表記（×100・小数第2位） | `0.1074` → `10.74%` |
| UNIX エポック秒（キー名に `Timestamp` / `Date` / `EpochDate` を含む） | `YYYY-MM-DD` に変換 | `1785825000` → `2026-08-05` |
| UNIX エポック ミリ秒（キー名に `Milliseconds` サフィックス） | `YYYY-MM-DD` に変換（÷1000） | `925948800000` → `1999-05-06` |
| 真偽値（`bool`） | `"はい"` / `"いいえ"` | `True` → `"はい"` |
| URL 文字列（`http` で始まる） | URL 文字列そのままの markdown リンク（streamlit.md §2.1） | クリック可能・リンク先が見える |
| dict / list 型 | `st.dataframe` / `st.json` 等（§5 参照） | そのまま `st.metric` に渡さない |
| 時価総額系（キー名に `MarketCap` を含む） | 兆円 / 億円（上記の閾値表） | `2100000000000` → `2.1兆円` |
| 円建て金額（`currency=JPY` の株価・気配・目標株価 等） | `X,XXX円` | `2899.5` → `2,900円`（整数丸め） |
| リスクスコア系（キー名末尾が `Risk`・値は1〜10 の整数） | `N (10段階・10=高リスク)` | `9` → `9 (10段階・10=高リスク)` |
| その他数値 | そのまま（浮動小数は `.2f` に整形） | `1.7368` → `1.74` |
| None / NaN / 空文字 | `"-"` | 常に |
