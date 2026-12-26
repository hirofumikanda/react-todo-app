# Todo App

React で作成した、シンプルな TODO アプリです。

公開ページ: https://hirofumikanda.github.io/react-todo-app/

## ベースにした書籍

本アプリは、以下の書籍に記載されている TODO アプリをベースにしています。

- [『プロフェッショナルWebプログラミング　React』](https://books.mdn.co.jp/books/3224303034/)（エムディエヌコーポレーション）

## 機能

### タスク一覧（`/`）

- タスクの作成
- タイトルの編集（Enter キーを押すか、入力欄からフォーカスを外すと保存）
- 完了・未完了の切り替え（完了したタスクのタイトルは編集不可）
- ゴミ箱への移動

### ゴミ箱（`/trash`）

- タスクの復元（復元後は未完了に戻る）
- タスクの完全な削除
- ゴミ箱を空にする（ゴミ箱内のタスクを一括削除）

タスクはブラウザの localStorage（キー: `taskList`）に保存されるため、再読み込みしても残ります。

## 使用技術

- React 19
- React Router 6
- Tailwind CSS 4
- class-variance-authority
- lucide-react（アイコン）
- Vite 6
- ESLint / Prettier

## セットアップ

```bash
npm install
npm run dev
```

起動後、ターミナルに表示される URL をブラウザで開いてください。

## スクリプト

| コマンド          | 内容                               |
| ----------------- | ---------------------------------- |
| `npm run dev`     | 開発サーバーを起動                 |
| `npm run build`   | 本番用にビルド（`dist/` に出力）   |
| `npm run preview` | ビルド結果をローカルで確認         |
| `npm run lint`    | ESLint でコードを検査              |
| `npm run format`  | Prettier で `src/` 配下を整形      |

## デプロイ

`main` ブランチにプッシュすると、GitHub Actions（`.github/workflows/deploy.yml`）が GitHub Pages へ自動でデプロイします。

リポジトリ名を変更する場合は、`vite.config.js` の `base` も合わせて変更してください。

## ディレクトリ構成

```
src/
├── main.jsx                      エントリーポイント
├── App.jsx                       ルーティング定義
├── index.css                     全体のスタイル（Tailwind CSS の読み込み）
├── components/
│   ├── AppLayout.jsx             サイドメニューを含む共通レイアウト
│   ├── CreateTaskForm.jsx        タスク作成フォーム
│   ├── TaskList.jsx              タスク一覧画面
│   ├── TaskItem.jsx              タスク一覧の各タスク
│   ├── TrashedTaskList.jsx       ゴミ箱画面
│   └── TrashedTaskItem.jsx       ゴミ箱の各タスク
└── hooks/
    ├── useTasks.js               タスクの取得・作成・更新・削除
    └── useLocalStorageState.js   localStorage と同期する state
```
