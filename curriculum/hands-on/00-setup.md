# 環境構築

RxJS 学習のための開発環境をセットアップします。

## 目次

1. [前提条件](#前提条件)
2. [プロジェクトセットアップ](#プロジェクトセットアップ)
3. [開発ツール設定](#開発ツール設定)
4. [動作確認](#動作確認)

---

## 前提条件

### 必須ソフトウェア

- **Node.js**: v18 以上（推奨: v20 LTS）
- **npm**: v9 以上 または **yarn**: v1.22 以上
- **エディタ**: Visual Studio Code 推奨

### インストール確認

```bash
node --version  # v18.0.0 以上
npm --version   # v9.0.0 以上
```

---

## プロジェクトセットアップ

### 1. 新規プロジェクト作成

```bash
# プロジェクトディレクトリ作成
mkdir rxjs-handson
cd rxjs-handson

# package.json 初期化
npm init -y
```

### 2. RxJS インストール

```bash
# RxJS のインストール
npm install rxjs

# TypeScript と開発ツールのインストール
npm install --save-dev typescript @types/node ts-node

# 開発サーバー（オプション）
npm install --save-dev vite
```

### 3. TypeScript 設定

`tsconfig.json` を作成:

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "lib": ["ES2020", "DOM"],
    "moduleResolution": "node",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules"]
}
```

### 4. プロジェクト構成

```bash
# ディレクトリ構造作成
mkdir -p src/exercises
mkdir -p src/examples
mkdir -p src/projects

# .gitignore 作成
cat > .gitignore << EOF
node_modules/
dist/
.DS_Store
*.log
EOF
```

最終的なディレクトリ構造:

```
rxjs-handson/
├── node_modules/
├── src/
│   ├── exercises/    # 演習ファイル
│   ├── examples/     # サンプルコード
│   └── projects/     # 実践プロジェクト
├── dist/
├── package.json
├── tsconfig.json
└── .gitignore
```

### 5. npm scripts 設定

`package.json` に以下を追加:

```json
{
  "scripts": {
    "dev": "ts-node",
    "build": "tsc",
    "start": "vite",
    "test": "echo \"No tests yet\""
  }
}
```

---

## 開発ツール設定

### VS Code 拡張機能

推奨する拡張機能をインストール:

1. **ESLint** - コード品質
2. **Prettier** - コードフォーマット
3. **RxJS Explorer** - RxJS 可視化

### VS Code 設定

`.vscode/settings.json` を作成:

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "typescript.updateImportsOnFileMove.enabled": "always",
  "typescript.suggest.autoImports": true
}
```

### Prettier 設定

`.prettierrc` を作成:

```json
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 80,
  "tabWidth": 2
}
```

---

## 動作確認

### 1. 基本的な Observable

`src/examples/01-hello-rxjs.ts` を作成:

```typescript
import { Observable } from 'rxjs';

// 最初の Observable
const observable$ = new Observable<string>((subscriber) => {
  subscriber.next('Hello');
  subscriber.next('RxJS');
  subscriber.next('World');
  subscriber.complete();
});

// 購読
observable$.subscribe({
  next: (value) => console.log('受信:', value),
  complete: () => console.log('完了'),
});
```

実行:

```bash
npm run dev src/examples/01-hello-rxjs.ts
```

期待される出力:

```
受信: Hello
受信: RxJS
受信: World
完了
```

### 2. オペレータの基本

`src/examples/02-operators.ts` を作成:

```typescript
import { of } from 'rxjs';
import { map, filter, take } from 'rxjs/operators';

// 1から10までの数値
of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10)
  .pipe(
    map((x) => x * 2), // 2倍にする
    filter((x) => x > 10), // 10より大きい
    take(3) // 最初の3つ
  )
  .subscribe({
    next: (value) => console.log(value),
    complete: () => console.log('完了'),
  });
```

実行:

```bash
npm run dev src/examples/02-operators.ts
```

期待される出力:

```
12
14
16
完了
```

### 3. DOM イベント（ブラウザ環境）

Vite で開発サーバーを起動する場合:

`index.html` を作成:

```html
<!DOCTYPE html>
<html lang="ja">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>RxJS ハンズオン</title>
  </head>
  <body>
    <h1>RxJS ハンズオン</h1>
    <button id="myButton">クリックしてください</button>
    <div id="output"></div>

    <script type="module" src="/src/main.ts"></script>
  </body>
</html>
```

`src/main.ts` を作成:

```typescript
import { fromEvent } from 'rxjs';
import { map, scan } from 'rxjs/operators';

const button = document.getElementById('myButton')!;
const output = document.getElementById('output')!;

// クリックイベントをカウント
fromEvent(button, 'click')
  .pipe(
    scan((count) => count + 1, 0),
    map((count) => `クリック回数: ${count}`)
  )
  .subscribe((message) => {
    output.textContent = message;
  });

console.log('RxJS アプリケーション起動');
```

開発サーバー起動:

```bash
npm start
```

ブラウザで `http://localhost:5173` を開き、ボタンをクリックして動作確認。

---

## トラブルシューティング

### よくあるエラー

#### 1. `Cannot find module 'rxjs'`

```bash
# RxJS を再インストール
npm install rxjs
```

#### 2. TypeScript のエラー

```bash
# TypeScript を再インストール
npm install --save-dev typescript
```

#### 3. `ts-node` が動かない

```bash
# ts-node を再インストール
npm install --save-dev ts-node @types/node
```

### ヒント

- **Node.js のバージョン**: v18以上を使用してください
- **import エラー**: `tsconfig.json` の `moduleResolution` を確認
- **型エラー**: `@types/node` がインストールされているか確認

---

## 開発のベストプラクティス

### 1. ファイル命名規則

```
examples/
  01-hello-rxjs.ts
  02-operators.ts
  03-subjects.ts

exercises/
  exercise-01.ts
  exercise-02.ts

projects/
  search-app/
  form-validation/
```

### 2. Observable の命名

```typescript
// ✅ $ サフィックスを使う
const clicks$ = fromEvent(button, 'click');
const data$ = http.get('/api/data');

// ❌ $ なし（混乱する）
const clicks = fromEvent(button, 'click');
```

### 3. unsubscribe の習慣

```typescript
// ✅ 常に unsubscribe を意識
const subscription = observable$.subscribe();

// 必要なくなったら
subscription.unsubscribe();

// または takeUntil を使う
observable$.pipe(takeUntil(destroy$)).subscribe();
```

---

## 次のステップ

環境構築が完了しました！

次は実際に手を動かして学習していきましょう:

- [基礎演習](01-basics-exercises.md) - Observable の基本操作
- [リアルタイム検索](02-realtime-search.md) - 実践的なアプリケーション

---

**ハンズオン準備完了チェックリスト**

- [ ] Node.js インストール済み
- [ ] プロジェクト作成完了
- [ ] RxJS インストール済み
- [ ] TypeScript 設定完了
- [ ] 動作確認完了（コンソール出力）
- [ ] VS Code 拡張機能インストール済み
- [ ] （オプション）ブラウザ環境の動作確認完了

[📚 カリキュラムトップに戻る](../../README.md)
