# TechShare - 技術記事共有アプリ

## 概要
技術記事を投稿・閲覧・検索できるWebアプリです。
エンジニアが学んだことをアウトプットし、シェアする場として設計しました。

🔗 **デモ**：https://tech-share-app-ten.vercel.app

## 画面
![alt text](トップ画面.png)

## 技術スタック
| 技術 | 選定理由 |
|---|---|
| React | コンポーネント設計でUIを整理するため |
| Vite | 高速なビルド環境を整えるため |
| Tailwind CSS | 素早くスタイリングし開発速度を上げるため |
| json-server | バックエンド実装に集中せずAPI設計を学ぶため |
| React Router | SPAでのページ遷移を自然に実装するため |

## 工夫したポイント
- Atomic Design でコンポーネントを設計し、再利用性を高めた
- カスタムフック（useSearch）に検索ロジックを分離した
- Context API でログイン状態をグローバルに管理した

## 難しかったこと
- ここまでのREADMEの内容は、ほぼ例をうつしましたが、ここからは今回やってみて実際に感じたことです。
- ちょっとしたミスや、様々なエラーの対応でかなり時間がかかりました。
- 今回はほぼ解説通りに作成するので精一杯でした。
- 求人応募時に使えるくらい、新しいものや、ポートフォリオを作成できるようになりたいです。

## セットアップ

### 1. リポジトリをクローンする
```bash
git clone [https://github.com/tana-hi/tech-share-app.git](https://github.com/tana-hi/tech-share-app.git)
cd tech-share-app

```

### 2. パッケージをインストールする

```bash
npm install

```

### 3. 環境変数を設定する

プロジェクト直下に `.env` ファイルを作成し、以下を記述します。

```env
VITE_API_URL=http://localhost:3000

```

### 4. APIサーバー（json-server）を起動する

```bash
npx json-server --watch db.json --port 3000

```

### 5. フロントエンドを起動する

別のターミナルを開き、以下を実行します。

```bash
npm run dev

```

起動後、ブラウザで `http://localhost:5173` にアクセスします。

```
