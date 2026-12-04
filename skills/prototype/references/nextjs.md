# Next.js プロトタイプの手順

フェーズ 1 で Next.js プロトタイプを選んだとき、または HTML モックから移行するときに読む。共通の流れ（画面分割プレビュー・デザインの方向性決め・自己検証・反復）は SKILL.md に従う。

## 関連スキル・ドキュメント

- Next.js のファイル規約・RSC 境界は、Next.js 同梱ドキュメント（`node_modules/next/dist/docs/`）と `next dev` が生成する `AGENTS.md` / `CLAUDE.md` に従う（16.3+）
- `vercel-react-best-practices` — 利用可能なら React/Next.js のパフォーマンスパターンに従う

## セットアップ（フェーズ 2）

パッケージマネージャは **pnpm** を使う（`npm`/`npx` は使わない）：

```bash
pnpm create next-app@latest <プロトタイプ名> --typescript --tailwind --eslint --app --src-dir --turbopack --use-pnpm --yes
cd <プロトタイプ名>
pnpm dlx shadcn@latest init -d
pnpm dlx shadcn@latest add <必要なコンポーネント>
```

- **`ERR_PNPM_IGNORED_BUILDS` でインストールが中断された場合**（pnpm 11+ は sharp 等のビルドスクリプトをデフォルトでブロックする）：生成された `pnpm-workspace.yaml` にはすでに `allowBuilds`/`ignoredBuiltDependencies` のプレースホルダが入っているので、**追記ではなくその既存ブロックを書き換えて**ビルドを許可し、`pnpm install` をやり直す（追記すると重複キーでエラーになる）
  ```yaml
  allowBuilds:
    sharp: true
    unrs-resolver: true
  ```
- shadcn コンポーネントは最初に使う分だけ追加し、反復中に必要になったら都度 `pnpm dlx shadcn@latest add` する
- dev server をバックグラウンドで起動する（`pnpm dev`）。**起動ログで実際の URL を確認する**（3000 番が使用中だと別ポートになる）

## デザインの方向性の反映（フェーズ 3）

- 方向性が決まったら、shadcn/ui のテーマ（`globals.css` の CSS 変数）とフォント設定に反映してから画面実装に入る

## 実装（フェーズ 4）

- App Router のページとして実装する
- データはハードコードのモックで十分（バックエンド・認証・テストは作らない）
