# AGENTS.md — Dance Routine

このファイルは、このリポジトリで作業するCodex等のエージェントに対する必須ルールです。回答・PR・作業報告は原則日本語、コード識別子は英語とします。

## 1. 最初に読むファイル

- [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md)：Phase 1の機能要件・対象外・初期54技。
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)：技術スタック・設計・テスト・CI/CD。
- [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md)：Git/GitHub操作、Storybook、Playwright MCP、PR作成の手順。
- [.github/pull_request_template.md](.github/pull_request_template.md)：PR本文テンプレート。
- [.gitmessage.txt](.gitmessage.txt)：コミットメッセージテンプレート。

本ファイルの運用ルールを守ります。要件の判断はREQUIREMENTS、実装方法はARCHITECTURE、Git/GitHub操作はDEVELOPMENTに従います。矛盾や未決事項があれば、勝手に仕様を拡張せず、作業報告で明示します。ユーザーの最新の明示指示による変更は関連文書にも反映します。

作業開始時は、プロジェクトルート、現在のブランチ、作業ツリー、remote、既存のユーザー変更を確認します。推測より実際のコード、設定、ログ、テスト、実行結果を優先し、実際に検証していない内容を確認済み・完了とは報告しません。

## 2. プロダクトの方針

- ソロダンサーが技を整理し、固定ルーティーンを作成し、メトロノーム／ドラムビートとともにイメトレするWeb/PWAです。
- HIPHOP・LOCK・HOUSEを優先します。星0は未習得、星1〜4が習得度で、星1以上の技をルーティーンへ新規追加できます。
- 固定の技や同じ技の反復は正常な用途です。ランダム生成、バトルシミュレーション、採点などに目的を広げません。
- Phase 1のみを実装します。動画はYouTube・Xの公式埋め込みのみとし、アップロード、動画ファイル保存、バックエンド、アカウントは不要です。
- 軽量・ローカル完結・レスポンシブを維持します。ダンスらしいテンポ感と滑らかなアニメーションを重視しますが、操作性を犠牲にしません。
- 要件にない機能、将来機能の先行実装、関係のないリファクタリング、ユーザーの変更の上書きを行いません。

## 3. 実装・設計ルール

### 技術スタック

- Svelte 5 + TypeScript + Vite（SvelteKitではない）
- pnpm、Tailwind CSS v4、Bits UI、@lucide/svelte
- Svelte Runes、Svelte標準アニメーション＋CSS、svelte-dnd-action、Web Audio API
- LocalStorage、JSONバックアップ、vite-plugin-pwa
- YouTube IFrame Player API、Storybook（@storybook/svelte-vite）、Vitest、Playwright MCP
- ESLint、Prettier、svelte-check、Husky、lint-staged、GitHub Actions

### 実装境界

- Simple Feature-Based Architectureを使い、UI、状態、純粋なロジック、ブラウザAPI処理を必要な範囲で分離します。
- DDDや過度な抽象化、不要な依存追加は禁止します。既存の実装とpackage.jsonを優先し、SSR、ルーター、バックエンド、DB、Redux/Zustand、Tone、動画アップロードなどを追加しません。
- UIはPropsとコールバックで構成し、Storybookからモックを注入できるようにします。保存や外部動画通信をStorybookの表示だけで開始しません。
- 半拍は整数Tickで扱い、音声の時間を基準に描画を同期します。タイムラインの並び順が正本であり、エイト区切りは派生表示です。
- パッケージの追加・更新時は公式情報、互換性、非推奨、ライセンスを確認し、lockfileをコミットします。
- 外部動画URL、LocalStorageの入力、JSONバックアップは許可された形式とエラー状態を検証します。秘密情報や個人情報をテストデータ・スクリーンショット・コミットに含めません。

### データとディレクトリ

- src/App.svelteは画面レイアウトとタブを担当します。
- 機能UIはsrc/components/と機能ディレクトリに置き、共有状態は.svelte.ts、純粋な計算とブラウザAPI境界はsrc/lib/に置きます。
- StorybookのコンポーネントはPropsとコールバックを中心にし、直接LocalStorageやアプリ全体の永続化へ依存させません。
- RoutineStep[]をタイムラインの正規データとし、ライブラリから追加する際はコピーを作ります。
- マスタリーレベルは0〜4、8カウントは0.5カウント単位、BPMは60〜160として扱います。
- 音声時計はAudioContext.currentTimeを使い、BPM変更、停止、シーク、ループ時はスケジューラを停止・再予約します。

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

## 4. デザイン・UI・Storybook

### デザイン工程

- 要件整理からワイヤーフレーム、デザインシステム、ビジュアル、実装、レスポンシブ、レビューまで複数工程を行う場合は/design-workflowを使用します。
- デザイン工程の開始時にDESIGN.config.mdを確認します。存在しない場合は、AGENTS.md、依存関係、テーマ、既存コード、Storybookを根拠にします。新たにDESIGN.config.mdを作成しません。
- 要件、ワイヤーフレーム、デザインシステム、ビジュアル案はdocs/design/に保存し、状態をdraft、approved、in-progress、blocked、verifiedのいずれかで明記します。
- Penpotを使う場合は、最初に現在のファイル、ページ、選択状態を確認します。既存ボードを破壊せず、ボードURL、ページ名、対象画面、状態、サイズ、エクスポート画像を記録します。
- デザインだけの変更では実装コードを変更しません。ワイヤーフレームとデザイン方針の承認前に、承認済みと表現しません。
- 画面を指定されていない場合の最初の案は、要件の主要画面である「技辞書／持ち技ライブラリ」を対象にします。仮定は成果物に明記します。
- docs/design/progress.mdを更新し、変更ファイル、Penpot情報、画像、検証、未解決事項、次の作業を残します。

### UI完了条件と証跡

- 新規または変更した独自UIにはStorybookのストーリーを追加・更新します。
- コンポーネント単体と必要な複合画面を、Playwright MCPで実際にブラウザ表示・操作して確認します。
- デザイン作成・変更、Storybookコンポーネント作成・変更時は、Playwright MCPでスクリーンショットを撮影し、PR本文と作業報告に添付または閲覧可能なリンクを記載します。UI変更前の画面が存在すればBeforeも撮影します。
- PC・スマートフォン両方を確認します。標準ビューポートはPC 1440x900、スマートフォン390x844です。状態、アニメーション、タッチ操作、キーボード操作を必要に応じて検証します。
- 実データや個人情報は使わず、モックデータで撮影します。外部埋め込みは原則モック表示で確認します。
- デザイン関連PRには、PenpotボードURL、Penpotデザイン画像、対象画面・状態、対象ビューポートを記載します。実装を含む場合は、Storybookまたは実ページの操作結果と画像も記載します。
- 選定した画像は原則docs/screenshots/<feature>/に保存します。公開リポジトリのPRで画像を直接添付できない場合は、コミットSHA固定のGitHub raw URLを使います。未許可の外部アップロードは行いません。
- MCPが使えない場合は理由を明示し、証跡要件未達として扱います。通常のPlaywright CLI等を黙って代替せず、撮影や確認を捏造しません。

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

## 5. Git/GitHub — 作業はPR作成まで

ユーザーが実装・修正・ドキュメント更新を依頼した場合、特に別の指示がない限り、Codexがブランチ作成からPR作成まで実施します。単なる質問、レビュー、相談ではリポジトリを変更しません。

1. git status --short --branch、remote、現在のブランチ、差分を確認します。未コミットのユーザー変更を消しません。
2. git fetch originし、最新のorigin/devを起点に作業ブランチを作ります。ブランチ名はfeature/<kebab-case>、fix/<kebab-case>、refactor/<kebab-case>、design/<kebab-case>、docs/<kebab-case>、test/<kebab-case>、chore/<kebab-case>のいずれかとします。既存の同一タスクブランチは安全に再利用します。
3. 要件確認 → 実装 → Storybook（UI変更時）→ テスト → Playwright MCPでUI確認・撮影（UI変更時）の順に進めます。
4. Lint修正、フォーマット、型チェック、テスト、本番ビルド、Storybookビルドを行い、差分を確認します。実行していない項目を成功扱いにしません。
5. Conventional Commits形式で、対象ファイルだけをステージしてコミットします。Huskyを回避しません。推奨形式はtype(scope): 日本語の要約です。
6. 作業ブランチをpushし、GitHub CLIまたは認可済みGitHubツールでbase: dev、head: 作業ブランチのPRを作成します。既存PRがあれば更新します。
7. PR本文に変更内容、関連要件、検証結果、UI証跡、未確認事項を記載し、最終回答でPR URLを提示します。

mainは公開用、devは統合用です。通常の作業ブランチは必ずdevから派生し、devに戻します。main/devへ直接コミット・pushしません。PRを勝手にマージしません。リリースはユーザーが指示した場合のみdev → mainのPRを作成します。強制push、履歴書き換え、未追跡ファイルの削除、保護設定変更、シークレット操作を無断で行いません。

devが存在しない初期セットアップだけは、ユーザーが許可した確認済みのorigin/mainからdevを作成できます。認証、権限、競合、検証失敗などで実行できない場合は、理由と実施済み範囲を報告します。成功したふりをしません。

### コミットメッセージ例

```text
docs(workflow): AGENTSとPR運用ルールを整備
docs(design): 技辞書画面のPenpotデザイン案を追加
feat(ui): 持ち技ライブラリの一覧を追加
fix(ui): タイムラインのタッチ操作を修正
```

## 6. 検証コマンド

実際のpackage.jsonに存在するscriptだけを使い、変更に応じて必要な範囲を実行します。

```sh
pnpm lint
pnpm format:check
pnpm check
pnpm test
pnpm build
pnpm build-storybook
pnpm ci
```

UI変更ではStorybookの対象storyを確認し、Playwright MCPでPCとスマートフォンの表示・操作・スクリーンショットを確認します。音声、タッチ、PWAオフラインなどブラウザ自動化で検証できない項目は未確認事項として残します。

## 7. 完了報告と引き継ぎ

実装内容、変更したブランチ、コミット、PR URL、テスト実行結果（成功・失敗・未実施）、UI画像またはそのリンク、残課題を簡潔に報告します。ユーザーに許可されていない公開・マージ・リリースは行いません。

長期作業やセッション切り替えが必要な場合は.codex/handoffs/を使います。index.md、active.md、個別のtask／threadファイルに、目的、決定事項、変更ファイル、検証結果、残課題、次の作業、更新日時を記録します。単発の小規模作業では不要な管理ファイルを増やしません。
