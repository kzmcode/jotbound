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
- `tests/node/setup-scripts.test.ts` は `.env.example` を読む。`.env.*` の読み取りを禁じたサンドボックスでは EPERM で落ちるが、コードの不具合ではない。

## 決まりごと

- `firestore.rules` はテンプレート。UID を直接書かず、`return [...]; // OWNER_UIDS` の行を残す。デプロイ用は `npm run rules:build` が `.env.local` の値から `.deploy/firestore.rules` に生成する（テスト用は `.e2e/`）。
- E2E のビルドは `.e2e/dist` に出す。本番の `dist/` を上書きしない。
- AI は E2E ではモック。実際の Firebase・Gemini には接続しない。
- `.env.local`・`.firebaserc`・サービスアカウント JSON はコミットしない。Firebase の Web 設定値は秘密ではないが、`VITE_FIREBASE_API_KEY` などの実値をリポジトリのファイルに書くと `check:secrets` が止める。
- 旧アプリ名は Lumiq。`lumiq-backup`（バックアップ形式）と `lumiq-drafts`（IndexedDB）は読み込み・移行のためだけに残している。新しいコードで旧名を使わない。
- コードのコメント、UI の文言、ドキュメントは日本語で書く。
