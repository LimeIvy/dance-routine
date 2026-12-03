# 技術スタック・アーキテクチャ

## 1. 採用技術

| 用途           | 技術                                                                |
| -------------- | ------------------------------------------------------------------- |
| Web UI         | Svelte 5（Runes）+ TypeScript + Vite（SvelteKitなし）               |
| CSS            | Tailwind CSS v4 + コンポーネントCSS                                 |
| UIプリミティブ | Bits UI                                                             |
| アイコン       | `@lucide/svelte`（旧 `lucide-svelte` は非推奨のため使用しない）     |
| D&D            | `svelte-dnd-action`                                                 |
| アニメーション | Svelte標準の transition / animate / motion + CSS                    |
| 音声           | Web Audio API、短いライセンス確認済みドラム音源                     |
| 状態管理       | Svelte Runes (`.svelte.ts`)                                         |
| 永続化         | LocalStorage + JSONバックアップ                                     |
| PWA            | `vite-plugin-pwa`                                                   |
| 外部動画       | YouTube IFrame Player API、X公式埋め込み                            |
| UI開発         | Storybook (`@storybook/svelte-vite`)、CDD                           |
| UI検証         | Playwright MCP（実ブラウザ・スクリーンショット）                    |
| 単体テスト     | Vitest                                                              |
| Lint           | ESLint + `eslint-plugin-svelte` + TypeScript ESLint                 |
| Format         | Prettier + `prettier-plugin-svelte` + `prettier-plugin-tailwindcss` |
| 型チェック     | `svelte-check`                                                      |
| Gitフック      | Husky + lint-staged                                                 |
| パッケージ管理 | pnpm、lockfile固定                                                  |
| CI             | GitHub Actions                                                      |
| デプロイ       | Cloudflare Pages標準GitHub連携                                      |

不要な実行時依存を追加しない。SSR、ルーター、バックエンド、DB、Redux/Zustand、Motionライブラリ、Tone.js、React Flow、動画アップロード基盤、WranglerによるCIデプロイは原則不要。バージョンは実際の package.json / pnpm-lock.yaml を優先し、互換性未検証の組み合わせを強制しない。

## 2. ディレクトリ構成（目標）

```text
src/
├── App.svelte
├── main.ts
├── app.css
├── components/
│   ├── ui/
│   ├── MasteryStars.svelte
│   └── stories/
├── features/
│   ├── library/
│   │   ├── MoveLibrary.svelte
│   │   ├── MoveCard.svelte
│   │   ├── MoveDetail.svelte
│   │   ├── library.svelte.ts
│   │   ├── presets.ts
│   │   └── stories/
│   ├── routine/
│   │   ├── RoutineEditor.svelte
│   │   ├── Timeline.svelte
│   │   ├── StepBlock.svelte
│   │   ├── routine.svelte.ts
│   │   ├── timeline.ts
│   │   └── stories/
│   ├── practice/
│   │   ├── PracticeView.svelte
│   │   ├── BeatIndicator.svelte
│   │   ├── Metronome.svelte
│   │   ├── practice.svelte.ts
│   │   └── stories/
│   └── video/
│       ├── ReferenceVideos.svelte
│       ├── YouTubePlayer.svelte
│       ├── XPlayer.svelte
│       ├── parseUrl.ts
│       └── stories/
├── lib/
│   ├── audio/
│   │   ├── engine.ts
│   │   ├── scheduler.ts
│   │   └── patterns.ts
│   └── storage.ts
└── types.ts
public/
├── audio/
└── icons/
.storybook/
.github/workflows/
.husky/
.vscode/
docs/
```

上記は責務の目安。空フォルダ・無意味なラッパーを量産しない。機能内にストーリーをまとめ、テストは対象ロジックの近くに配置する。

## 3. 責務と依存方向

- App：レスポンシブな画面構成、タブ切り替え、機能の組み合わせ。
- Feature：機能固有UIと状態。汎用UIを components に、ブラウザAPIや純粋な処理を lib に分離。
- `.svelte.ts`：必要な共有状態。フォーム入力・ダイアログ・ドラッグの一時状態はローカル。派生データは `$derived` 等で計算し、重複保存しない。
- `lib`：Svelteに依存しない純粋な計算やWeb APIアダプター。UIのDOMやストアを直接操作しない。
- 循環依存を避ける。機能間の操作は必要な公開関数またはApp側で調停。ライブラリからのコピー追加は新規ブロックIDで行う。
- Storybookで独立表示できるよう、表示用コンポーネントはPropsとコールバックを基本とする。グローバル保存データを直接変更しない。

## 4. データモデル（実装の初期案）

```ts
type Genre = 'HIPHOP' | 'LOCK' | 'HOUSE' | 'OTHER';
type MasteryLevel = 0 | 1 | 2 | 3 | 4;
type SpecialKind = 'groove' | 'free' | 'stop' | 'pose' | 'walk' | 'transition';

type ReferenceVideo = {
  id: string;
  provider: 'youtube' | 'x';
  url: string;
  title?: string;
  memo?: string;
  startSeconds?: number; // YouTubeのみ
  endSeconds?: number; // YouTubeのみ
};

type MoveDefinition = {
  id: string;
  genre: Genre;
  nameJa: string;
  nameEn: string;
  categories: string[];
  defaultTicks: number;
  description: string;
};

type MoveProgress = {
  masteryLevel: MasteryLevel;
  isFavorite: boolean;
  isWantToLearn: boolean;
  memo: string;
  customListIds: string[];
  referenceVideos: ReferenceVideo[];
};

type RoutineStep = {
  id: string;
  durationTicks: number;
  memo?: string;
} & ({ kind: 'move'; moveId: string } | { kind: 'special'; special: SpecialKind });

type Routine = {
  id: string;
  title: string;
  genres: Genre[];
  bpm: number;
  memo: string;
  steps: RoutineStep[];
  referenceVideos: ReferenceVideo[];
  updatedAt: string;
};

type SavedData = {
  schemaVersion: number;
  customMoves: MoveDefinition[];
  moveProgress: Record<string, MoveProgress>;
  customLists: { id: string; name: string }[];
  routines: Routine[];
  settings: Record<string, unknown>; // 実装時に具体的な型を定義
};
```

`isLearned` は廃止。初期技とユーザーの進捗はIDで結合し、進捗が未登録なら星0。プリセットは固定IDを維持し、初期データの更新でユーザーの設定を失わない。参照中の自作技削除は無断でブロックを消さない（削除制限を初期案とする）。インポートは型ガード・バリデーションとスキーマバージョンで管理。再生状態は永続化対象外。

## 5. タイムライン

- `TICKS_PER_BEAT = 2`、`TICKS_PER_EIGHT = 16`。0.5拍 = 1 Tick、4拍 = 8 Tick。
- データの正本は順序付き `RoutineStep[]`。絶対開始位置・エイト区切り・合計拍数は計算で求める。
- エイトをまたぐ表示上の分割は同じブロックIDへの参照とし、保存時に別の技へ分割しない。
- ライブラリからの追加はコピー、タイムライン内は移動。タッチ・キーボード・ボタン操作も提供する。
- 可変長ブロックや複数エイト間D&Dは早期にプロトタイプ検証する。標準D&DアニメーションとSvelte FLIPのtransform競合に注意する。

## 6. 音声エンジン

- `AudioContext.currentTime` を唯一の再生クロックにする。UIは `requestAnimationFrame` 等で現在位置を導出し、別の拍タイマーで進めない。
- スケジューラは短い間隔（初期値25ms）で約100ms先まで音声を予約する。音源はデコード済みAudioBufferを使い、再生ごとにAudioBufferSourceNodeを生成する。
- ドラムの16分音符等のイベント位置は音声パターン内部で扱う。ルーティーンの半拍Tickとは分離する。
- BPM変更・停止・シーク・ループ切替時は予約済み音源を適切に停止／再予約し、二重再生を防ぐ。ループ末尾は排他的な境界として扱う。
- ユーザー操作からAudioContextを初期化・resumeする。バックグラウンドやiOS等の制約を実機検証する。
- UIの高頻度更新は必要な箇所に限定。アニメーションの視覚同期は端末遅延の影響を受けるため実測で確認する。
- 音源の再配布ライセンス・出典を記録する。無断の楽曲サンプリングは行わない。

## 7. UI・PWA・データ保護

- Bits UIはアクセシブルなDialog、Select等を利用。ダンス固有UIは自作する。CSSトランジションとSvelte標準機能を優先し、`prefers-reduced-motion` を尊重する。
- レスポンシブ、可視フォーカス、色以外の状態表示、タッチしやすい操作領域を確保する。
- PWAはHTTPS、manifest、アイコン、Service Workerを設定し、アプリ本体と音源をキャッシュ。ユーザーの編集を失わないよう更新適用タイミングを設計する。
- YouTube/Xはキャッシュ対象外。許可したホストと動画IDを検証し、任意HTMLを実行しない。外部通信はユーザーが動画を開くまで遅延する。
- LocalStorage保存の例外処理、容量超過、バージョン移行、不正JSONを考慮する。失敗を隠さない。
- パフォーマンス予算（目標、未計測）：初期JS gzip 200KB以内、CSS gzip 30KB以内、音源500KB以内、自前配信全体1MB程度。外部埋め込みとStorybookは除外。実測に基づいて見直す。

## 8. 検証

Vitestで習得度の追加制限、半拍・エイト分割、同一技の複数追加、並び替え、BPMと時間変換、ループ境界、URL解析、バックアップの往復と不正入力をテスト。ブラウザAPI依存は必要に応じモックする。

Storybookで主要状態、PC/スマホ、アニメーション、D&Dを確認。Playwright MCPで実ブラウザ操作とスクリーンショットを取得。音声の聴感、タッチ実機、PWAオフラインはブラウザ自動操作だけで保証できないため別途実機確認する。未確認を明記する。

## 9. CI/CD

- コミット前：Husky + lint-stagedでステージ済み対象をESLint `--fix` とPrettier `--write`。CIでは書き換え・自動コミットを行わず検証のみ。
- GitHub Actions：作業PR（base dev/main）と dev/main のpushで、Lint、format check、svelte-check、Vitest、本番ビルド、Storybookビルド。依存は `pnpm install --frozen-lockfile`。Node/pnpmはローカル・CI・Pagesで合わせる。Node 24を初期候補、pnpmは packageManager で固定。
- Cloudflare Pages：GitHubリポジトリを連携し、production branchはmain、framework preset None、rootはリポジトリ直下、outputは `dist`。初回は `pnpm build`、品質環境が整ったら `pnpm lint && pnpm format:check && pnpm check && pnpm test && pnpm build` をbuild commandにする。
- PagesのGit連携とGitHub Actionsは独立して走る。Actions成功をPagesが自動で待つ前提にしない。必須チェックはPages側でも実行し、dev/mainのPR必須チェックを設定する方針（実際の保護設定変更はユーザー承認が必要）。
- Pages環境変数：`NODE_VERSION`（ローカルに合わせる）、`PNPM_VERSION`（固定版）、`HUSKY=0`。トークン・Wrangler・GitHub Secretsによるデプロイは不要。
- Storybook別Pagesプロジェクトを公開する場合は同じリポジトリ/main、build `pnpm build-storybook`、output `storybook-static`。公開要否・アクセス制御はユーザー確認。アプリのPWAキャッシュには含めない。
- プレビュー環境の公開可否もユーザー方針に従う。個人データを含めない。
