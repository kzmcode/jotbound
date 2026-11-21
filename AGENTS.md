# Jotbound

## 環境

- Node 24（`.nvmrc` は 24.22.1、`engines` は `>=24.22.0`）。シェルの既定が別の版なら、先に Node 24 を PATH に入れる。
- `npm install` の `prepare` で `core.hooksPath=.githooks` が設定され、pre-commit で `check-secrets --staged` が走る。`--ignore-scripts` で入れたときは設定されない。

## コマンド

```sh
npm run typecheck                         # tsc -b
npm run lint                              # eslint .
npm test                                  # Vitest（tests/unit と tests/node）
npx vitest run tests/unit/notes.test.tsx  # 1ファイルだけ
npx vitest run -t "テスト名の一部"          # 名前で絞る
npm run build                             # tsc -b && vite build（dist/ に出力）
npm run test:rules                        # Security Rules（Firestore Emulator、Java 21 以上）
npm run test:e2e                          # Emulator + Playwright（初回は npx playwright install chromium）
npm run check:secrets                     # 公開ファイルに秘密情報がないか
```

- `test:rules` と `test:e2e` は `firebase emulators:exec` の中でテストを動かす。引数を足しても Vitest / Playwright には渡らない。
- `tests/rules/` は `vitest.rules.config.ts` 専用で、`npm test` には含まれない。
- サンドボックスの外で実行が必要なもの:
  - `npm test`: `tests/node/setup-scripts.test.ts` が `.env.example` を読む。`.env.*` の読み取りを禁じた環境では EPERM で落ちるが、コードの不具合ではない。
  - `test:rules` と `test:e2e`: Emulator がローカルのポートを開き、firebase-tools が `~/.config` に書き込む。

## 決まりごと

- `firestore.rules` はテンプレート。UID を直接書かず、`return [...]; // OWNER_UIDS` の行を残す。デプロイ用は `npm run rules:build` が `.env.local` の値から `.deploy/firestore.rules` に生成する（テスト用は `.e2e/`）。
- E2E のビルドは `.e2e/dist` に出す。本番の `dist/` を上書きしない。
- AI は E2E ではモック。実際の Firebase・Gemini には接続しない。
- 旧アプリ名は Lumiq。`lumiq-backup`（バックアップ形式）と `lumiq-drafts`（IndexedDB）は読み込み・移行のためだけに残している。新しいコードで旧名を使わない。
- コードのコメント、UI の文言、ドキュメントは日本語で書く。

## してはいけないこと

- `.env` / `.env.local` を読む・コミットする。`.firebaserc`・サービスアカウント JSON もコミットしない。
- Firebase の Web 設定値（`VITE_FIREBASE_API_KEY` など）の実値をリポジトリのファイルに書く（秘密ではないが `check:secrets` が止める）。
- `npm run deploy` を確認なしに実行する（本番の Firebase に公開される）。

## 完了の条件

- `npm run typecheck`、`npm run lint`、`npm test` が通る。
- `firestore.rules` を変えたら `npm run test:rules`、画面の流れを変えたら `npm run test:e2e` も通す。
- コミット前に `npm run check:secrets` で秘密情報がないことを確かめる（pre-commit が有効なら自動で走る）。
