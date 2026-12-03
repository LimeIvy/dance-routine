# 開発・Git/GitHub運用ガイド

## 1. ブランチ戦略

```text
main ────────────────────────────────────●  本番（リリースPRのマージ）
                                         ↑
dev  ──●────────●────────●───────────────┘  開発統合
       └─ feature/move-library ──┘
                └─ fix/timeline-drag ───┘
```

図は概念図。すべての通常作業ブランチの起点は最新の `origin/dev` であり、他の作業ブランチから派生させない。`main` は公開専用、`dev` は統合専用。通常PRは必ずdev宛て。リリースのみ、明示依頼に基づきdev→mainのPRを作る。

| 接頭辞    | 用途                   | 例                       |
| --------- | ---------------------- | ------------------------ |
| feature/  | 機能追加・UI新設       | feature/mastery-stars    |
| fix/      | 不具合修正             | fix/timeline-drag        |
| refactor/ | 振る舞いを変えない改善 | refactor/audio-engine    |
| docs/     | 文書変更               | docs/update-requirements |
| chore/    | 設定・依存・保守       | chore/setup-ci           |
| test/     | テスト追加・修正       | test/routine-ticks       |

名前は英小文字のkebab-case。原則1タスク1ブランチ1PR。ブランチ作成前に既存ブランチとPRを確認し、同一タスクを重複させない。

## 2. Codexが実施する操作

### 2.1 開始時

```sh
git status --short --branch
git remote -v
git fetch origin
git branch -a
gh auth status
gh pr list --state open --base dev
```

- 現在の作業内容とユーザー変更を確認。未コミット変更が衝突する場合は切り替え・stash・resetを勝手に行わず停止する。並行作業が必要で安全に分離できる場合は別worktreeを検討する。
- `origin/dev` が存在しない場合、勝手にmainを起点にしない。初回セットアップとしてユーザーが明示承認した場合のみmainの確認済みコミットからdevを作成・pushして以後の基点とする。
- 認証済みGitHub CLI (`gh`) または認可済みGitHub連携を利用。未認証・権限不足の場合は秘密情報を表示・保存せず、必要な設定を報告する。

### 2.2 作業ブランチ作成

作業ツリーが安全で、devが存在することを確認した後に実行する。以下は例。

```sh
git switch -c feature/mastery-stars origin/dev
```

既存タスクブランチの場合は内容を確認して再利用する。必要に応じ最新devを取り込むが、共有済み履歴の書き換えやforce pushは禁止。

### 2.3 実装・確認

関連要件と既存コードを読み、必要な変更だけを実施する。UI変更はStorybook追加／更新、Playwright MCP操作・撮影を行う（後述）。

推奨package.jsonスクリプト名：

| コマンド               | 用途                                                         |
| ---------------------- | ------------------------------------------------------------ |
| `pnpm dev`             | Vite開発サーバー                                             |
| `pnpm storybook`       | Storybook起動（6006）                                        |
| `pnpm lint:fix`        | ESLint修正                                                   |
| `pnpm format`          | Prettier整形                                                 |
| `pnpm lint`            | ESLint検証                                                   |
| `pnpm format:check`    | Prettier検証                                                 |
| `pnpm check`           | svelte-check                                                 |
| `pnpm test`            | Vitest run                                                   |
| `pnpm build`           | Vite本番ビルド                                               |
| `pnpm build-storybook` | Storybook本番ビルド                                          |
| `pnpm ci`              | lint → format:check → check → test → build → build-storybook |

既存package.jsonを確認し、未定義のスクリプトを実行済みとしない。初期構築ではスクリプト自体を整備する。全体フォーマットが無関係な差分を生む場合は対象ファイルに限定し、他者変更を上書きしない。

### 2.4 コミット・push

```sh
git diff --check
git status --short
git diff
# 変更した対象ファイルのみ指定してステージする
git add <対象ファイル>
git diff --cached
git commit -m "feat(library): 習得度の星表示を追加"
git push -u origin feature/mastery-stars
```

`<対象ファイル>` は実際のファイル名に置換。機密ファイル、無関係な変更、ビルド出力、ログを含めない。Huskyを回避しない。コミット後に生成差分が残っていないか確認する。

### 2.5 PR作成

```sh
gh pr create --base dev --head feature/mastery-stars --title "feat(library): 習得度の星表示を追加" --body-file <作成したPR本文.md>
```

`.github/pull_request_template.md` を基に本文を作成する。プレースホルダーや架空の成功結果を残さない。既存PRがある場合は `gh pr edit` 等で更新する。PR作成後、URL・base/head・ステータスを確認する。CIの失敗が確認できれば修正し再pushする。まだ実行中なら実行中と報告し、成功したと記載しない。

通常は必須検証に成功してからReady PRを作成。環境要因で未実施項目がある場合は理由を明記し、ユーザーが作業途中のPRを求める場合などはDraft PRにする。PR作成はマージ許可ではない。Codexは勝手にマージ・リリース・main/devへの直接pushをしない。

## 3. コミット・PRの命名

Conventional Commits形式：`<type>(<scope>): <変更概要>`。概要は日本語で簡潔に書く。scopeは変更対象を英小文字で示す（不要なときは省略可）。

| type     | 用途                     | 例                                          |
| -------- | ------------------------ | ------------------------------------------- |
| feat     | 機能追加                 | feat(routine): 半拍単位のカウント編集を追加 |
| fix      | 不具合                   | fix(audio): ループ時の二重再生を修正        |
| refactor | 内部改善                 | refactor(storage): 保存処理を分離           |
| docs     | 文書                     | docs: 開発手順を更新                        |
| style    | 挙動を変えないコード整形 | style: Prettierでコードを整形               |
| test     | テスト                   | test(timeline): エイト境界のテストを追加    |
| chore    | 保守                     | chore: pnpm依存を整理                       |
| ci       | CI設定                   | ci: PRの品質チェックを追加                  |
| build    | ビルド・配信設定         | build(pwa): 音源キャッシュを設定            |

機能に影響する視覚変更は `feat(ui)` や `fix(ui)` を使う。`style` はコード整形用。破壊的変更は `!` と本文の `BREAKING CHANGE:` を用い、必要な移行手順を説明する。PRタイトルは同じ形式を推奨。コミットは論理的に分け、無意味な `update`・`fix bugs` を避ける。

`.gitmessage.txt` はテンプレート。手動コミット用に必要なら以下を設定（ローカル設定のみ）。Codexの `git commit -m` にも同じ形式を適用する。

```sh
git config --local commit.template .gitmessage.txt
```

## 4. Storybook + Playwright MCP

### 4.1 UI開発の流れ

1. 既存コンポーネントとテーマを確認する。デザイン指示がある場合は既存の指定に従う。
2. UIをPropsで分離し、ストーリーを追加・更新する。基本は `.stories.ts`、状態を持つ複雑な例はSvelte CSF等を利用する（利用可能な設定を確認）。
3. `pnpm storybook` または必要に応じ `pnpm dev` を起動する。既存のサーバーを確認して重複起動しない。
4. Playwright MCPのブラウザ機能を使い、実際のStorybookストーリーまたはVite画面を開く。初期表示、操作後、レスポンシブ、コンソールエラー等を検証する。
5. 画像を撮影し、PRと最終報告へ添付。問題があれば修正して再撮影する。

### 4.2 ストーリーの最低限の対象

| コンポーネント               | 主な状態                                                |
| ---------------------------- | ------------------------------------------------------- |
| MasteryStars                 | 0〜4、変更、無効状態                                    |
| MoveCard / MoveLibrary       | お気に入り、検索結果なし、長い技名、星0と星1以上        |
| Timeline / StepBlock         | 空、複数エイト、半拍、エイトまたぎ、選択中・再生中・D&D |
| BeatIndicator / PracticeView | 停止・再生、現在／次の技、BPM変化                       |
| ReferenceVideos              | YouTube、X、読み込み中、失敗、オフライン（モック）      |
| AppLayout / RoutineEditor    | PC、スマホ、基本操作フロー                              |

既存のBits UIプリミティブすべてにストーリーは不要。UI変更に関係する状態を選ぶ。

### 4.3 スクリーンショット規約（必須）

- 新規デザイン・デザイン修正・Storybookコンポーネント追加／修正は必ず **Playwright MCP** で撮影。CLIや自作画像だけでは完了としない。
- 画面サイズの初期基準：PC 1440×900、スマホ 390×844。コンポーネントの単体撮影は適切な表示幅に調整可。レスポンシブに影響がある場合は両方撮る。
- 既存UIを修正する場合は可能な限りBefore/Afterを同じ画面・モック・サイズで撮影する。新規UIはAfterのみで可。アニメーションは操作確認と必要な状態の画像を残す（静止画だけで滑らかさを保証しない）。
- 画像例：`docs/screenshots/feature/mastery-stars/mastery-stars-desktop-after.png`、`docs/screenshots/feature/mastery-stars/mastery-stars-mobile-after.png`。
- 撮影前にロード完了を待ち、個人情報・認証情報・秘密URL・実ユーザーデータを写さない。不要な大画像を大量に残さない。PR用に選んだ画像だけを保存する。
- GitHub CLIのPR本文では画像を自動アップロードできると仮定しない。認可済みの添付方法が利用可能なら使用し、利用不可なら選定画像を上記のパスにコミット・pushし、PRに閲覧可能な画像リンクを記載する。公開repoならコミットSHAで固定した raw URL をMarkdown画像として使用できる。非公開repoはアクセス制御を維持し、認証済み閲覧者が開けるGitHub blob URLを併記する。表示可否を確認し、インライン表示できなければ明記する。
- 例（実際のowner/repo/SHA/パスに置換し、存在確認後に使用）：

```md
### PC — After

![PC: 習得度UI](https://raw.githubusercontent.com/OWNER/REPO/COMMIT_SHA/docs/screenshots/feature/mastery-stars/mastery-stars-desktop-after.png)

[GitHubで画像を開く](https://github.com/OWNER/REPO/blob/COMMIT_SHA/docs/screenshots/feature/mastery-stars/mastery-stars-desktop-after.png)
```

外部の公開画像ホスティングへ無断アップロードしない。MCPが利用不能な場合は未検証とし、代替方法を使う場合もユーザーに明示する。UI証跡を取得できないままReady扱いにしない。

## 5. PR完了チェック

- 要件と差分が一致し、関係のない変更がない。
- lint / format:check / check / test / build / build-storybook の実行結果が明示されている。
- UI変更ならStorybookとPlaywright MCP撮影・操作確認を実施し、証跡をPRに添付している。
- dev起点の作業ブランチがpushされ、PRのbaseがdevである（リリース例外を除く）。
- PR URLが確認でき、マージは行っていない。

## 6. 初期環境構築の確認順序

既存ローカルプロジェクトを確認して不足箇所だけ整備する。新規作成で上書きしない。

1. Svelte/Vite/TypeScript、pnpm lockfile、Tailwind、Bits UI等の依存。
2. ESLint/Prettier/svelte-check、VSCode設定（任意）、Husky/lint-staged。Tailwind v4のクラス整形には必要に応じてPrettierの `tailwindStylesheet` を実際のCSS入口へ設定する。
3. Storybook、Vitest、PWA設定、検証用の最小テスト。
4. GitHub Actions CI、main/dev運用（devがなければ初回作成について確認）。
5. Cloudflare PagesのGit連携と初回ビルド。品質チェックの設定。Storybookの別公開は任意。
6. Playwright MCPがCodexから利用できることを確認し、最初のUIで撮影→PR添付まで検証。

## 7. 最終報告テンプレート

```md
## 実装内容

- ...

## Git / GitHub

- ブランチ: feature/...
- コミット: ...
- PR: ...（base: dev / head: ...）
- CI: 成功 / 失敗 / 実行中 / 未確認

## 検証

- Lint: ...
- Format: ...
- 型チェック: ...
- Vitest: ...
- Build: ...
- Storybook: ...
- Playwright MCP: ...

## UI証跡

- PC: ...
- スマホ: ...

## 残課題・未確認事項

- ...
```
