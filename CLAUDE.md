# CLAUDE.md

このファイルは、このリポジトリで作業する Claude Code (claude.ai/code) 向けのガイダンスです。
機能一覧・使い方・計算の前提は README.md を正とし、ここには「コードを触るときに知っておくこと」だけを書く。

どのプロジェクトにも共通するルールは `.claude/rules/` に分けてあり（ClaudeProjectTemplate から取り込み）、セッション開始時に自動で読み込まれる。
このファイルには **このプロジェクト固有の情報** だけを書く。

## プロジェクト概要

所得税・住民税シミュレーター。令和8年（2026年）分の所得税と、その所得にかかる令和9年度の住民税を試算するアプリ（デスクトップと Android）。税制は2026年10月時点のもの。

- 対象: Windows などのデスクトップと Android（パッケージ名 `io.github.masterlink.taxsimulator`）
- デフォルトブランチは `master`

## 技術スタック

| 層 | 技術 |
|---|---|
| アプリ基盤 | Tauri 2（`tauri-plugin-dialog`, `tauri-plugin-fs`） |
| 計算エンジン | Rust（edition 2021）、serde / serde_json |
| 画面 | React 19 + TypeScript + Vite（素の CSS。グラフだけ Recharts を使う） |

## コマンド

```bash
npm install                       # 依存関係のインストール
npm run app:dev                   # アプリ起動（Vite + Rust）。npm run dev は Vite のみで計算できない
npm run build                     # フロントの型チェックとビルド（tsc && vite build）
npm run tauri android dev         # Android 実機・エミュレータで起動
npm run tauri android build -- --aab  # Google Play 用 AAB

# コミット前に通すチェック（CI の test ジョブと同じ）
cd src-tauri && cargo fmt --check && cargo clippy --all-targets -- -D warnings && cargo test --lib && cd ..
npx tsc --noEmit

cd src-tauri && cargo fmt         # 整形（1行120字まで。設定は src-tauri/rustfmt.toml）
```

- CI は PR と `master` への push ごとに、Claude Code の設定の検査（`.github/workflows/claude-config.yml` の `claude-config`。テンプレートの管理ファイルなので書き換えない）と、フロントのビルドと Rust の fmt・clippy・テスト（`ci.yml` の `test`）、依存の脆弱性（`ci.yml` の `audit`: `npm audit`・`cargo audit`。週1回の定期実行も）を実行する。
- `cargo build` / `cargo test` で warning を出さない（CI では `RUSTFLAGS=-D warnings`）。
- **バージョンの記載箇所**（`/release` で書き換える）: `package.json`、`package-lock.json`、`src-tauri/Cargo.toml`・`Cargo.lock`、`src-tauri/tauri.conf.json`。Android の versionName・versionCode は `tauri.conf.json` の `version` から決まる（例: `0.1.0` → versionCode 1000）ため、Google Play に上げ直すたびに上げる。

## 構成と責務

```
src-tauri/src/
  lib.rs              Tauri コマンド（calculate / prefectures / save_scenario / load_scenario / save_draft / load_draft / salary_curve）
  tax/
    mod.rs            計算の本体 compute() と公開 API calculate()
    model.rs          入出力のデータモデル（serde, camelCase）
    params/           税率・控除額・料率などの定数（分野ごとのファイル。mod.rs ですべて再公開する）
    curve.rs          給与収入を変えたときの内訳（年収別のグラフ用）
    deductions.rs     給与所得、人的控除、保険料控除、医療費控除
    savings.rs        控除ごとの節税額（その控除がない場合との差）
    social.rs         社会保険料の概算
    stocks.rs         株式の配当・譲渡損益（口座ごとの損益、損益通算、繰越控除、配当控除）
    comparison.rs     株式の課税方式ごとの税額の比較
    foreign_tax.rs    外国税額控除
    housing_loan.rs   住宅ローン控除（年末残高からの計算、住民税からの控除限度額）
    misc_income.rs    雑所得（公的年金等・副業）と、給与と年金の両方がある場合の所得金額調整控除
    monthly.rs        年額を月ごとの額に直す（住民税の特別徴収、手取りの月平均）
    validation.rs     入力の矛盾などの警告
    tests.rs          手計算した例と照合する統合テスト
src/
  App.tsx             状態管理、Rust 呼び出し、保存/読込
  types.ts            model.rs に対応する TS 型と初期値
  components/
    Fields.tsx        入力部品（MoneyInput など）
    InputForm.tsx     入力フォーム
    sections/         入力フォームのうち分けたセクション（株式・雑所得・住宅ローン）
    ResultPanel.tsx   結果表示
    IncomeChart.tsx   年収別の手取りグラフ（Recharts。別チャンクに分けて遅延読み込みする）
src-tauri/gen/android/  Android プロジェクト（手を加えているので `tauri android init` で再生成しない）
  app/build.gradle.kts  リリース署名（keystore.properties があるときだけ）
  app/src/main/java/.../MainActivity.kt  システムバー・キーボードの余白処理
```

### 設計の原則

- **計算はすべて Rust で行う。** フロントに税の計算ロジックを書かない（表示用の合計など自明なものは除く）。
- **フロントは入力を集め、`calculate` コマンドを呼び、結果を表示するだけ。** 入力が変わるたびに全体を再計算する（デバウンス 120ms）。
- **制度の数値は `params/` にだけ置く。** 計算コードに金額や率をじかに書かない。
- **所得税と住民税の違いは `Kind`（`IncomeTax` / `Resident`）で切り替える。** 同じ処理を税ごとに複製しない。
- 入力は変更のたびにアプリのデータフォルダの `draft.json` に自動保存し、起動時に復元する。

## プロジェクト固有のルール

### 金額・率・端数

- 金額は **`i64` の円**。計算経路で `f64` を使わない。`f64` は表示用の出力（実効税率など）に限る。
- 率は整数で持ち、単位を定数名かコメントで明示する（例：`_X1000` は 1/1000 % 単位で、9.85% は `9_850`）。
- 掛け算と割り算は `mul_div`（i128 経由）を使い、桁あふれを防ぐ。
- 端数処理は法令どおりに行い、その場所にコメントで根拠を書く。
  - 課税所得：1,000円未満切捨て
  - 所得税・住民税所得割：100円未満切捨て
  - 生命保険料控除：1円未満切上げ（`ceil_div`）
  - 社会保険料の本人負担：50銭以下切捨て
- 住民税の所得割と税額控除は `[市町村, 道府県]` の配列で別々に計算・端数処理する。

### パラメータ（`params/`）

- 新しい値には、根拠（法令の条文・通達・公表資料）と適用年をドキュメントコメントで書く。
- 区分ごとに変わる値は表（スライスや構造体の配列）で持ち、`if` の連鎖で書かない。
- 期間限定の特例（例：基礎控除の特例加算は令和8・9年分のみ）は、そうとわかるコメントを付ける。
- マジックナンバー禁止。1回しか使わない値でも `params/` に名前付きで置く。
- 年度に依存する値と制度の構造（計算式）を混ぜない。将来は年度ごとのパラメータセットに切り替えられるようにしておく。

### Rust

- 入出力の構造体は `#[serde(rename_all = "camelCase", default)]` を付け、古い保存ファイルでも読めるようにする。フィールドを追加するときは `Default` で妥当な値になること。
- enum は `#[serde(rename_all = "camelCase")]` を付ける。
- `unwrap()` / `expect()` は、入力によって失敗しない箇所だけで使う。Tauri コマンドのエラーは `Result<_, String>` で、日本語のメッセージにして返す。
- 計算関数は副作用のない純粋関数にする（I/O は `lib.rs` のコマンドだけ）。
- ファイルの読み書きは `std::fs` ではなく `tauri_plugin_fs::FsExt`（`app.fs()`）で行う。Android のファイル選択画面は `content://` URI を返すため。フォルダの作成だけは API がないので `std::fs` を使う（アプリのデータフォルダに限る）。
- 警告は `warnings: Vec<String>` に日本語で追加する。panic で済ませない。
- **`compute()`（`tax/mod.rs`）にこれ以上処理を足さない。** 新しい計算は独立した関数かモジュールに書き、`compute()` からは呼ぶだけにする。
- 1関数はおおむね80行以内、1ファイルはおおむね500行以内を目安にする（`.claude/rules/coding.md` の目安より緩いのは、税の計算は分けると条文との対応が追いにくくなるため）。超えそうなら先に分割する。
- 所得税と住民税で共通の処理は、`Kind` を引数に取る1つの関数にする。
- 新しい控除・税額控除は「入力 → 控除額」の純粋関数として書き、`DeductionItem` に変換するのは呼び出し側で行う。

### セキュリティ

- Webview から受け取ったパスでファイルを読み書きしない。保存・読込はコマンドの中で `tauri_plugin_dialog` のダイアログを開き、ユーザーが選んだファイルだけを扱う（`save_scenario` / `load_scenario` を参照）。
- `capabilities/default.json` には画面が実際に呼ぶ権限だけを入れる（現在は `core:default` のみ）。プラグインの権限を足す前に、Rust のコマンドで済ませられないか考える。
- `tauri.conf.json` の CSP を `null` に戻さない。`'unsafe-inline'`・`'unsafe-eval'`・外部オリジンを足さない。CSP は本番ビルドにだけ効く（`npm run tauri dev` の dev サーバーには付かない）ので、変えたら `npm run tauri build -- --debug` で確かめる。
- npm の依存を足す・上げるときは `npm audit` を、Rust の依存では `cargo audit` を通す。公開から日の浅い版は避ける。
- Android の署名鍵（`*.jks`・`*.keystore`・`keystore.properties`）はコミットしない。

### TypeScript / React

- `types.ts` は `model.rs` と手作業で同期している。**Rust のモデルを変えたら、同じ変更で `types.ts`（型と `defaultInput`）も直す。**
- 金額は `MoneyInput`、真偽は `Check`、選択肢は `Select` を使う。素の `<input>` を増やさない。
- 状態の更新は `useSection` で作る部分更新関数を使い、イミュータブルに行う。
- 色は `App.css` の CSS 変数で指定し、ライトとダークの両方で読めるようにする。グラフの系列の色は `--series-*`（見分けやすさを検証した組み合わせなので、変えるときはライト・ダークの両方で検証し直す）。
- UI ライブラリはグラフ（Recharts）に限る。入力部品などは引き続き素の CSS と `Fields.tsx` で作る。
- スマホ幅（860px 以下、入力/結果をタブで切り替え）でも崩れないこと。タッチ操作の大きさは `@media (max-width: 860px)` 内で調整する。
- UI の文言は日本語。税の用語は国税庁の表記に合わせる（例：「寄附金」、「寄付金」とは書かない）。

### テスト

- 計算ロジックを変えたら、`tests.rs` に手計算した期待値のテストを追加・更新する。期待値の導出過程をコメントに書く。
- 区分の境界値（例：給与収入 1,360,000 円と 1,370,000 円）を必ずテストする。
- 小さな関数の単体テストは、その関数と同じファイルの `#[cfg(test)] mod tests` に置く。

### 税制改正への対応手順

1. 一次情報（国税庁・財務省・総務省・e-Gov法令・協会けんぽ・厚労省）で確認する。推測で値を埋めない。
2. `params/` を更新する（根拠と適用年をコメントに書く）。
3. 計算方法が変わる場合だけ計算コードを直す。
4. テストの期待値を更新し、新しい境界値のテストを追加する。
5. `README.md` の「反映している主な制度」と、画面ヘッダーの対象年度の表記を更新する。

### 計算の前提と簡略化

前提と簡略化の一覧は README.md の「簡略化していること」を正とする。計算の前提を変えたら、同じ PR で README を更新する。コードを読むうえで特に効いてくるものは次のとおり。

- 保存ファイルの旧形式（`stocks.capitalGain` / `declareCapitalGain`）は `TaxInput::normalized()` で口座1つに移す。
- ミニマム税（極めて高い所得への負担の適正化措置）は計算せず、警告だけ出す。
- 雑所得は金額によらず所得税にも含める（給与以外の所得20万円以下の申告不要は、警告で知らせるだけ）。

### Android のリリース（`.claude/rules/android-release.md` との違い）

Android 版のリリースは `.claude/rules/android-release.md` に従う。ただし Tauri のアプリなので、次の 3 点は変えている。

- **`versionCode` は Tauri が `tauri.conf.json` の `version` から計算する**（`MAJOR*1000000 + MINOR*1000 + PATCH`。`0.2.0` → 2000）。ルールの「リリースごとに 1 増やす」ではないが、バージョンを上げれば必ず増える。デスクトップ版と同じ 1 か所でバージョンを管理するため、`versionCode` を別に持たない。
- **署名は `src-tauri/gen/android/keystore.properties` から行う**（ルールの環境変数 `ANDROID_UPLOAD_*` ではない）。
- **`.github/workflows/android-release.yml` は置かない**。テンプレートのワークフローはリポジトリ直下の `./gradlew` でビルドする前提で、Node.js・Rust・`tauri android build` が要るこのアプリはビルドできないため。AAB は手元で `npm run tauri android build -- --aab` で作り、Play にアップロードする。

### リファクタリング

- リファクタリングでは計算結果を1円も変えない。
- 着手前に、対象部分の境界値テストが揃っているか確認し、足りなければ先に追加する。
- 公開 API（Tauri コマンド名、`TaxInput` / `TaxResult` の JSON 形式）を変えると保存ファイルの互換性が壊れる。変える場合はリネームではなく、`#[serde(alias = ...)]` などで古い形式も読めるようにする。
- 既知のリファクタリング候補（着手するときは、テストが通る状態を保ちながら1項目ずつ進める）:

| 対象 | 現状 | 目標 |
|---|---|---|
| `tax/mod.rs` の `compute()` | 約400行で、所得・株式・所得税・住民税の計算が一体になっている | `income.rs`（給与・株式）、`income_tax.rs`、`resident_tax.rs` に分け、`compute()` は組み立てるだけにする |
| 年度パラメータ | `params/` の定数がグローバル | `struct TaxYearParams` にまとめ、計算に引数で渡す（複数年度に対応しやすくする） |
| 型の同期 | `types.ts` を手作業で同期している | `ts-rs` や `specta` で Rust から TS 型を生成する |
| `InputForm.tsx` | 一部のセクションは `components/sections/` に分けたが、残りは1ファイル（約480行） | 残りのセクションも `components/sections/*.tsx` に分ける |
| ふるさと納税の上限探索 | `compute()` を二分探索で約20回呼ぶ | 寄附に依存しない部分を前計算して再利用する（速度が問題になってから着手） |

## 未確定事項

- フロント（TypeScript）には lint・フォーマッタ・テストが無い。`.claude/rules/testing.md` の対象になる判定は Rust 側に集めているが、フロントに ESLint・Prettier を入れるかは未定。
- ClaudeProjectTemplate から取り込んだ PowerShell ツール向けのフック（`.claude/settings.json` の `"if": "PowerShell(git commit *)"` 等）が Claude Code 上で実際に発火するかは未確認。フックのスクリプト自体は CI の `claude-config` で検査している。
