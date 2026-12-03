# AGENTS.md

このファイルは C:\Developments\VRChat\dance-routine の統括ルールです。ユーザーの指示を最優先とし、ここに記載したプロジェクト固有のルール、docs の仕様書、既存コードの順に確認して作業します。

## 1. 基本方針

- ユーザーが最終決定者であり、Codexは調査・設計・実装・検証を行う共同開発者です。
- 回答、進捗、作業結果、引き継ぎは原則として日本語で記述します。コード、識別子、コマンド、ログ、既存の命名規則は必要に応じて原文を維持します。
- 結論を先に伝え、根拠、変更内容、検証結果、残課題を簡潔に示します。
- 推測より実際のコード、設定、ログ、テスト、実行結果を優先します。実際に検証していない内容を「確認済み」「完了」と報告しません。
- 変更範囲を最小限にし、既存の設計、公開API、データ形式、命名規則、ユーザーの変更を尊重します。
- 目的が明確な低リスク作業は自律的に進めます。結果が大きく変わる仕様の曖昧さ、外部公開、認証・権限変更、破壊的操作は確認します。

## 2. 情報源とプロジェクト設定

優先順位は次のとおりです。

1. 現在のユーザー指示と安全上の制約
2. この AGENTS.md とより近い場所の AGENTS.md
3. docs/REQUIREMENTS.md、docs/ARCHITECTURE.md、docs/DEVELOPMENT.md、docs/design/
4. 既存コード、package.json、ロックファイル、Storybook、テスト
5. 使用ライブラリの実際のバージョンの公式ドキュメント

- DESIGN.config.md が存在する場合は、デザイン作業の開始時に必ず読みます。存在しない場合は、既存の AGENTS.md、依存関係、テーマ、コードを根拠にします。
- 仕様と実装が矛盾する場合は、無断で仕様を変えず、差分と判断を報告します。
- 秘密情報、個人情報、.env の値、トークン、ログ、キャッシュ、ビルド成果物を出力・コミットしません。

## 3. プロジェクト概要と設計境界

このプロジェクトは、ソロダンサーが技を整理し、8カウント単位のルーティンを作成し、メトロノーム／ドラム音で練習するPWAです。Phase 1では、サーバー、ログイン、クラウド同期、採点、ランダムルーティン生成、練習履歴を追加しません。

### 技術スタック

- Svelte 5 Runes、TypeScript、Vite（SvelteKitではない）
- Tailwind CSS v4、コンポーネント固有CSS、Bits UI、@lucide/svelte
- svelte-dnd-action、Svelteのtransition／animate／motion、Web Audio API
- LocalStorageとJSONバックアップ、PWA、YouTube IFrame Player API
- Storybook（@storybook/svelte-vite）、Vitest、Playwright MCP
- ESLint、Prettier、svelte-check、Husky、lint-staged、GitHub Actions、pnpm

既存の実装と package.json を優先し、不要な依存、SSR、ルーター、バックエンド、DB、Redux／Zustand、Tone、動画アップロードなどを追加しません。

### 依存方向とデータ

- src/App.svelte は画面レイアウトとタブを担当します。
- 機能UIは src/components/ と機能ディレクトリに置き、共有状態は .svelte.ts、純粋な計算とWeb API境界は src/lib/ に置きます。
- Storybookのコンポーネントはpropsとcallbackを中心にし、直接LocalStorageやアプリ全体の永続化へ依存させません。
- RoutineStep[] をタイムラインの正規データとし、ライブラリから追加する際はコピーを作ります。
- マスタリーレベルは0〜4、ジャンルは既存仕様の値、8カウントは0.5カウント単位で扱います。BPMの範囲は60〜160です。
- 音声時計は AudioContext.currentTime を使い、BPM変更、停止、シーク、ループ時はスケジューラを停止・再予約します。

主なディレクトリの責務は次のとおりです。

```text
src/App.svelte
src/main.ts
src/app.css
src/components/ui/
src/components/        # 共有・機能UI
src/lib/audio/         # 音声再生・スケジューリング
src/lib/storage/       # LocalStorage・JSONバックアップ
src/types/
src/stories/
docs/design/
docs/screenshots/
.github/workflows/
```

## 4. デザインとUIの進め方

### デザイン工程

- 要件整理からワイヤーフレーム、デザインシステム、ビジュアル、実装、レスポンシブ、レビューまで複数工程を行う場合は /design-workflow を使用します。
- 要件、ワイヤーフレーム、デザインシステム、ビジュアル案は docs/design/ に保存し、状態を draft、approved、in-progress、blocked、verified のいずれかで明記します。
- Penpotを使う場合は、最初に現在のファイル・ページ・選択状態を確認します。既存ボードを破壊せず、ボードURL、ページ名、対象画面、状態、サイズ、エクスポート画像を記録します。
- デザインだけの変更では実装コードを変更しません。ワイヤーフレームとデザイン方針の承認前に、承認済みと表現しません。
- 画面を指定されていない場合の最初の案は、要件の主要画面である「技辞書／持ち技ライブラリ」を対象にします。仮定は成果物に明記します。
- docs/design/progress.md を更新し、変更ファイル、Penpot情報、画像、検証、未解決事項、次の作業を残します。

### UI証跡

- 新規デザイン、UIの見た目変更、Storybookコンポーネント変更ではスクリーンショットを取得します。
- 標準ビューポートはPC 1440x900、スマートフォン 390x844 です。既存UIの変更はBefore／After、新規画面はAfterを用意します。
- デザイン関連PRには、PenpotのボードURLとPenpotのデザイン画像を必ず添付します。実装まで含む場合は、Storybookまたは実ページをPlaywright MCPで操作したスクリーンショットも添付します。
- 選定した画像は原則 docs/screenshots/<feature>/ に保存します。公開リポジトリのPRで画像を直接添付できない場合は、コミットSHA固定のGitHub raw URLを使います。未許可の外部アップロードは行いません。
- スクリーンショットに秘密情報、個人情報、トークンを含めません。画像を取得できなかった場合は、未取得の理由をPRと最終報告に明記します。

### Storybookルール

UIの見た目を変更する場合は、下記の管理ブロックを含むStorybookルールに従います。
<!-- BEGIN:storybook-skills -->
<!-- Storybook updates this section on upgrade. Remove both markers to keep your own edits. -->

## Storybook

For every change to how the UI looks (you create, change, or delete a component, story, style, theme, or design token), follow these steps in order. First invoke the Storybook skills of steps 1 and 2, before you edit any file. Then follow each skill at its step.

1. `/component-docs`: look up the components to reuse, with their props and usage examples, before you edit any file.
2. `/write-stories`: every component you create or change gets stories, written with the current best practices for this Storybook version and this project.
3. To test stories in the CLI run:
   ```sh
   npx storybook tools test run [files...]   # every story, or these story files
   npx storybook tools test run --changed    # the stories your changes affect
   ```
4. ALWAYS inform the user about the `/ui-review` skill after a change the user can see: "Use the /ui-review skill to see the changed components in Storybook"

<!-- END:storybook-skills -->

## 5. Git、ブランチ、コミット

### ブランチ戦略

- main は公開・リリース用、dev は統合用です。通常のPRは必ず dev をbaseにします。
- 通常の作業ブランチは、最新の origin/dev から作成します。別の作業ブランチやローカルの古い dev を基点にしません。
- dev がまだ存在しない初期セットアップだけは、ユーザーが許可した確認済みの origin/main から dev を作成します。
- リリース時の dev から main へのPR以外で、main や dev へ直接コミット・マージしません。
- 1つの目的、1つの作業ブランチ、1つのPRを原則とします。機能、デザイン、ドキュメントなど目的が違う変更を同じブランチに混ぜません。
- 作業開始時は git status --short --branch、git remote -v、git fetch origin、git branch -a、必要に応じて gh pr list --state open --base dev を確認します。
- 未コミットのユーザー変更がある場合、勝手にstash、reset、switch、上書きを行いません。

ブランチ名は小文字のkebab-caseで、次の接頭辞を使います。

```text
feature/<feature-name>   # 機能追加・UI機能
fix/<bug-name>           # バグ修正
refactor/<scope>         # リファクタリング
design/<screen-name>     # Penpot・デザイン案
docs/<scope>             # ドキュメント・運用ルール
test/<scope>             # テスト
chore/<scope>            # 設定・保守
```

例：feature/mastery-stars、design/move-library、docs/project-governance。

### コミット

Conventional Commits形式で、要約は日本語にします。

```text
<type>(<scope>): <日本語の要約>
```

使用するtypeは feat、fix、refactor、docs、style、test、chore、ci、build です。UIの見た目・操作変更は feat(ui) または fix(ui)、文章や運用ルールは docs(workflow)、Penpot成果物は docs(design) を基本とします。

推奨例：

```text
docs(workflow): AGENTSとPR運用ルールを整備
docs(design): 技辞書画面のPenpotデザイン案を追加
feat(ui): 持ち技ライブラリの一覧を追加
fix(ui): タイムラインのタッチ操作を修正
```

update、misc、fix bugs のように内容が分からない要約は避けます。破壊的変更はtypeに ! を付け、本文に BREAKING CHANGE: を記載します。必要に応じて .gitmessage.txt を git config --local commit.template .gitmessage.txt で設定します。

コミット前に対象ファイルだけをstageし、少なくとも次を確認します。

```sh
git diff --check
git status --short
git diff --staged
```

Huskyやlint-stagedを --no-verify で迂回しません。push後はリモートブランチ、PRのbase、CI状態を確認します。force push、履歴改変、他者の変更を消す操作は行いません。

## 6. PRルール

- PRテンプレートは .github/pull_request_template.md を使います。
- 通常のPRのbaseは dev、リリースPRだけ main です。
- PRタイトルはコミットと同じConventional Commits形式を推奨します。
- 概要、変更内容、関連要件、検証結果、影響範囲、未確認事項を記載します。
- UI・デザイン関連PRでは、PenpotボードURL、Penpot画像、対象ビューポート、実装後のStorybook／Playwright画像を該当する範囲で必ず記載します。
- PRを作成・公開しても、ユーザーの指示なしにマージしません。
- 公開リポジトリにpushする前に、秘密情報、個人情報、不要なファイル、ビルド成果物がないことを確認します。

## 7. 検証コマンド

実際の package.json に存在するscriptだけを使い、変更に応じて必要な範囲を実行します。

```sh
pnpm lint
pnpm format:check
pnpm check
pnpm test
pnpm build
pnpm build-storybook
pnpm ci
```

実装変更では関連するlint、format、型チェック、テスト、buildを実行します。UI変更ではStorybookの対象storyを確認し、Playwright MCPでPCとスマートフォンの表示・操作・スクリーンショットを確認します。音声、タッチ、PWAオフラインなどブラウザ自動化で検証できない項目は未確認事項として残します。

## 8. 引き継ぎ

長期作業やセッション切り替えが必要な場合は .codex/handoffs/ を使います。index.md、active.md、個別のtask／threadファイルに、目的、決定事項、変更ファイル、検証結果、残課題、次の作業、更新日時を記録します。単発の小規模作業では不要な管理ファイルを増やしません。
