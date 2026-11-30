# ts-study

TypeScriptを勉強したい

## 環境構築

以下のコマンドで環境構築しました。

```bash
# プロジェクトの初期化。質問は全てYes。
npm init -y

# 開発用のツールをインストール
# typescript: TypeScript本体
# tsx: TypeScript ファイルをビルドせずに直接・高速に実行できるツール
# @types/node: Node.js標準モジュール
# eslint: 静的解析ツール
# @eslint/js: ESLint公式の推奨ルールセット
# typescript-eslint: ESLintでTypeScriptを扱えるようにするパッケージ
# prettier: コードフォーマッター
# eslint-config-prettier: ESLintとPrettierのルールが競合しないようにするパッケージ
npm install -D typescript tsx @types/node eslint @eslint/js typescript-eslint prettier eslint-config-prettier

# tsconfig.json の自動生成
npx tsc --init
```
