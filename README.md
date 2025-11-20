# Go 言語で PATH 内の実行ファイルとインストール元を判定する CLI ツールを作る学習カリキュラム

## 🎯 カリキュラム概要
- **期間：2〜4週間**（1日 1〜2 時間ペース）
- 実際にツールを作りながら Go の基礎〜応用を習得
- 最終成果物：
  「PATH 内の実行可能ファイルを列挙し、インストール元（brew / apt / pip / go / asdf / unknown）を判定する CLI ツール」

---

## 🧩 カリキュラム全体ステップ

---

## STEP 0：環境準備（1日）

### 学ぶこと
- Go のインストールとバージョン確認
- `go mod init` によるプロジェクト作成
- VSCode + Go 拡張の設定

### 課題
- `go run` で Hello World を実行

---

## STEP 1：PATH を取得する（1〜2日）

### 学ぶこと
- `os.Getenv()` で環境変数を取得
- `filepath.SplitList()` で PATH を分解
- スライスとループ

### 課題
- `$PATH` を行ごとに出力する CLI を作る

---

## STEP 2：ディレクトリ内の実行可能ファイルを列挙（2〜3日）

### 学ぶこと
- `os.ReadDir` の利用
- `os.Stat` でファイルモード取得
- 実行ビット判定（`mode & 0o111 != 0`）
- 構造体（struct）とスライス

### 課題
- ディレクトリパスを入力として実行可能ファイル一覧を返す関数を作成

---

## STEP 3：PATH の全ディレクトリを走査（2〜3日）

### 学ぶこと
- 自作パッケージの分割 (`internal/scanner`)
- エラーハンドリング
- map を活用した重複排除

### 課題
- PATH 内のすべてのフォルダを走査して実行ファイル一覧を作成

---

## STEP 4：インストール元の推定ロジックを実装（3〜5日）

### 学ぶこと
- `strings` パッケージでの文字列処理
- 条件分岐（if / switch）
- symlink の解析 (`os.Lstat`, `os.Readlink`)

### 課題
- 以下を識別する関数を作成
  - Homebrew
  - apt/yum（system package）
  - pip（user/system）
  - Go (`GOBIN` / `GOPATH/bin`)
  - asdf
  - Unknown

---

## STEP 5：CLI フレームワーク（Cobra）導入（3〜4日）

### 学ぶこと
- cobra の基本構造（root/subcommand）
- フラグ（`--json`, `--source`）の追加
- `go install` による CLI 配布

### 課題
- `path-inspector scan` の実装
- JSON / テーブル形式の出力追加

---

## STEP 6：テストコード導入（3〜4日）

### 学ぶこと
- `testing` パッケージ
- テーブルドリブンテスト
- temp directory を使ったテスト

### 課題
- detector（インストール元推定）のテスト作成
- scanner（PATH 走査）のテスト作成

---

## STEP 7：レポート出力の強化（2〜3日）

### 学ぶこと
- `text/tabwriter` を使った整形出力
- JSON と Markdown 出力

### 課題
- 次の形式に対応
  - `--format table`
  - `--format json`
  - `--format md`

---

## STEP 8：応用（任意・深掘り）

### 応用内容
1. **インストール元の逆引き精度向上**
   - brew → `brew list --verbose`
   - apt → `dpkg -S`
   - pip → `pip show` 解析
   - Go → `go version -m` で build info 抽出

2. **パフォーマンス最適化**
   - goroutine と channel を使った並列スキャン
   - worker pool 実装

3. **CI/CD 連携**
   - GitHub Actions でビルド
   - cross-build（Linux/macOS）
   - Release 自動生成

---

## STEP 9：仕上げ（1〜2日）

### 学ぶこと
- README の整備
- `version` コマンド追加
- Linter（golangci-lint）導入

### 完了条件
- PATH 全体スキャン
- 実行ファイル + パス + インストール元を正確に判定
- CLI として配布可能な品質

---

## ✔️ カリキュラムまとめ（チェックリスト）

| ステップ | 到達点 |
|---------|--------|
| 0 | Go 開発環境が動く |
| 1 | PATH の取得と分解 |
| 2 | 実行可能ファイルの列挙 |
| 3 | PATH 全体スキャン |
| 4 | インストール元判定ロジック |
| 5 | CLI 実装（cobra） |
| 6 | テストコード導入 |
| 7 | レポート出力の強化 |
| 8 | 応用（逆引き / 並列化） |
| 9 | 完成版 CLI のリリース |

---

## 🎯 次のステップ
この Markdown を **プロジェクトの README.md にしても良い**レベルです。

必要であれば以下も作成できます：

- GitHub README のテンプレート
- cobra を導入した初期プロジェクト一式
- STEP1～3 のスターターコード
- 逆引きロジック強化の設計書

どれを進めますか？
