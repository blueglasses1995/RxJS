# 実践課題1: リアルタイム検索

## 目次

1. [学習目標](#学習目標)
2. [要件定義](#要件定義)
3. [ステップバイステップ実装](#ステップバイステップ実装)
4. [完成コード](#完成コード)
5. [発展課題](#発展課題)

---

## 学習目標

この課題を通じて以下を習得します:

- `debounceTime` - 入力の遅延
- `distinctUntilChanged` - 重複入力の除去
- `switchMap` - 前のリクエストのキャンセル
- `catchError` - エラーハンドリング
- `tap` - デバッグとログ

**実務での応用**: 検索ボックス、オートコンプリート、API統合

---

## 要件定義

### 機能要件

1. **リアルタイム検索**
   - ユーザーが入力すると自動的に検索
   - 300ms の入力待機時間（debounce）
   - 同じ検索語は API を呼ばない

2. **ユーザーエクスペリエンス**
   - ローディング表示
   - 結果表示
   - エラー表示
   - 空の入力ハンドリング

3. **パフォーマンス**
   - 前のリクエストは自動キャンセル
   - 不要な API 呼び出しを削減

### 技術仕様

- TypeScript
- RxJS v7+
- GitHub API を使用（ユーザー検索）

---

## ステップバイステップ実装

### Step 1: プロジェクトセットアップ

```bash
# プロジェクトディレクトリ
mkdir -p src/projects/search-app
cd src/projects/search-app
```

`index.html` を作成:

```html
<!DOCTYPE html>
<html lang="ja">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>GitHub ユーザー検索</title>
    <style>
      * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
      }

      body {
        font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
        padding: 40px 20px;
        background: #f5f5f5;
      }

      .container {
        max-width: 600px;
        margin: 0 auto;
        background: white;
        padding: 30px;
        border-radius: 8px;
        box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
      }

      h1 {
        margin-bottom: 20px;
        color: #333;
      }

      input {
        width: 100%;
        padding: 12px 16px;
        font-size: 16px;
        border: 2px solid #ddd;
        border-radius: 4px;
        outline: none;
        transition: border-color 0.2s;
      }

      input:focus {
        border-color: #0366d6;
      }

      .status {
        margin-top: 10px;
        padding: 10px;
        border-radius: 4px;
        font-size: 14px;
      }

      .loading {
        background: #fff3cd;
        color: #856404;
      }

      .error {
        background: #f8d7da;
        color: #721c24;
      }

      .results {
        margin-top: 20px;
      }

      .user {
        display: flex;
        align-items: center;
        padding: 15px;
        border: 1px solid #e1e4e8;
        border-radius: 4px;
        margin-bottom: 10px;
        transition: background 0.2s;
      }

      .user:hover {
        background: #f6f8fa;
      }

      .user img {
        width: 50px;
        height: 50px;
        border-radius: 50%;
        margin-right: 15px;
      }

      .user-info h3 {
        margin: 0 0 5px 0;
        color: #0366d6;
      }

      .user-info p {
        margin: 0;
        color: #586069;
        font-size: 14px;
      }

      .debug {
        margin-top: 20px;
        padding: 15px;
        background: #f6f8fa;
        border-radius: 4px;
        font-family: 'Courier New', monospace;
        font-size: 12px;
        max-height: 200px;
        overflow-y: auto;
      }

      .debug-item {
        margin-bottom: 5px;
        color: #586069;
      }
    </style>
  </head>
  <body>
    <div class="container">
      <h1>GitHub ユーザー検索</h1>

      <input
        type="text"
        id="searchInput"
        placeholder="GitHub ユーザー名を入力..."
      />

      <div id="status"></div>
      <div id="results" class="results"></div>
      <div id="debug" class="debug"></div>
    </div>

    <script type="module" src="./main.ts"></script>
  </body>
</html>
```

### Step 2: 基本的な Observable セットアップ

`main.ts` を作成:

```typescript
import { fromEvent } from 'rxjs';
import { map } from 'rxjs/operators';

// DOM 要素の取得
const searchInput = document.getElementById('searchInput') as HTMLInputElement;
const statusDiv = document.getElementById('status')!;
const resultsDiv = document.getElementById('results')!;
const debugDiv = document.getElementById('debug')!;

// デバッグログ
let debugLogs: string[] = [];

function addDebugLog(message: string) {
  const timestamp = new Date().toLocaleTimeString();
  debugLogs.push(`[${timestamp}] ${message}`);
  if (debugLogs.length > 10) debugLogs.shift();
  debugDiv.innerHTML = debugLogs
    .map((log) => `<div class="debug-item">${log}</div>`)
    .join('');
}

// 入力イベントを Observable に変換
const searchTerm$ = fromEvent<InputEvent>(searchInput, 'input').pipe(
  map((event) => (event.target as HTMLInputElement).value)
);

// 購読してログ
searchTerm$.subscribe((term) => {
  addDebugLog(`入力: "${term}"`);
  console.log('検索語:', term);
});
```

**確認**: 入力するとデバッグログに表示される

### Step 3: debounceTime の追加

```typescript
import { fromEvent } from 'rxjs';
import { map, debounceTime } from 'rxjs/operators';

const searchTerm$ = fromEvent<InputEvent>(searchInput, 'input').pipe(
  map((event) => (event.target as HTMLInputElement).value),
  debounceTime(300) // 300ms 待つ
);

searchTerm$.subscribe((term) => {
  addDebugLog(`300ms後: "${term}"`);
  console.log('検索語:', term);
});
```

**確認**: 入力を止めてから300ms後にログが表示される

### Step 4: distinctUntilChanged の追加

```typescript
import { fromEvent } from 'rxjs';
import { map, debounceTime, distinctUntilChanged } from 'rxjs/operators';

const searchTerm$ = fromEvent<InputEvent>(searchInput, 'input').pipe(
  map((event) => (event.target as HTMLInputElement).value),
  debounceTime(300),
  distinctUntilChanged() // 変更があった場合のみ
);

searchTerm$.subscribe((term) => {
  addDebugLog(`変更検出: "${term}"`);
  console.log('検索語:', term);
});
```

**確認**: 同じ値を入力してもログが出ない

### Step 5: 空文字のフィルタリング

```typescript
import { fromEvent } from 'rxjs';
import {
  map,
  debounceTime,
  distinctUntilChanged,
  filter,
} from 'rxjs/operators';

const searchTerm$ = fromEvent<InputEvent>(searchInput, 'input').pipe(
  map((event) => (event.target as HTMLInputElement).value.trim()),
  debounceTime(300),
  distinctUntilChanged(),
  filter((term) => term.length > 0) // 空文字を除外
);
```

### Step 6: API 関数の作成

```typescript
// GitHub API の型定義
interface GitHubUser {
  login: string;
  id: number;
  avatar_url: string;
  html_url: string;
}

interface GitHubSearchResponse {
  items: GitHubUser[];
  total_count: number;
}

// GitHub API 検索関数
function searchGitHubUsers(term: string): Promise<GitHubUser[]> {
  const url = `https://api.github.com/search/users?q=${encodeURIComponent(
    term
  )}&per_page=5`;

  return fetch(url)
    .then((response) => {
      if (!response.ok) {
        throw new Error(`HTTP Error: ${response.status}`);
      }
      return response.json();
    })
    .then((data: GitHubSearchResponse) => data.items);
}
```

### Step 7: switchMap で API 呼び出し

```typescript
import { fromEvent, from } from 'rxjs';
import {
  map,
  debounceTime,
  distinctUntilChanged,
  filter,
  switchMap,
  tap,
} from 'rxjs/operators';

const searchTerm$ = fromEvent<InputEvent>(searchInput, 'input').pipe(
  map((event) => (event.target as HTMLInputElement).value.trim()),
  debounceTime(300),
  distinctUntilChanged(),
  filter((term) => term.length > 0),
  tap((term) => {
    addDebugLog(`API 呼び出し: "${term}"`);
    showLoading();
  }),
  switchMap((term) => from(searchGitHubUsers(term)))
);

// UI 更新関数
function showLoading() {
  statusDiv.innerHTML = '<div class="status loading">検索中...</div>';
  resultsDiv.innerHTML = '';
}

function showResults(users: GitHubUser[]) {
  statusDiv.innerHTML = '';

  if (users.length === 0) {
    resultsDiv.innerHTML = '<p>結果が見つかりませんでした</p>';
    return;
  }

  resultsDiv.innerHTML = users
    .map(
      (user) => `
    <div class="user">
      <img src="${user.avatar_url}" alt="${user.login}" />
      <div class="user-info">
        <h3>${user.login}</h3>
        <p><a href="${user.html_url}" target="_blank">プロフィールを見る</a></p>
      </div>
    </div>
  `
    )
    .join('');

  addDebugLog(`結果: ${users.length}件`);
}

searchTerm$.subscribe(showResults);
```

### Step 8: エラーハンドリング

```typescript
import { fromEvent, from, of } from 'rxjs';
import {
  map,
  debounceTime,
  distinctUntilChanged,
  filter,
  switchMap,
  tap,
  catchError,
} from 'rxjs/operators';

const searchTerm$ = fromEvent<InputEvent>(searchInput, 'input').pipe(
  map((event) => (event.target as HTMLInputElement).value.trim()),
  debounceTime(300),
  distinctUntilChanged(),
  filter((term) => term.length > 0),
  tap((term) => {
    addDebugLog(`API 呼び出し: "${term}"`);
    showLoading();
  }),
  switchMap((term) =>
    from(searchGitHubUsers(term)).pipe(
      catchError((error) => {
        addDebugLog(`エラー: ${error.message}`);
        showError(error.message);
        return of([]); // 空の配列を返して継続
      })
    )
  )
);

function showError(message: string) {
  statusDiv.innerHTML = `<div class="status error">エラー: ${message}</div>`;
  resultsDiv.innerHTML = '';
}
```

---

## 完成コード

`main.ts` の完全版:

```typescript
import { fromEvent, from, of } from 'rxjs';
import {
  map,
  debounceTime,
  distinctUntilChanged,
  filter,
  switchMap,
  tap,
  catchError,
  startWith,
} from 'rxjs/operators';

// DOM 要素
const searchInput = document.getElementById('searchInput') as HTMLInputElement;
const statusDiv = document.getElementById('status')!;
const resultsDiv = document.getElementById('results')!;
const debugDiv = document.getElementById('debug')!;

// 型定義
interface GitHubUser {
  login: string;
  id: number;
  avatar_url: string;
  html_url: string;
}

interface GitHubSearchResponse {
  items: GitHubUser[];
  total_count: number;
}

// デバッグログ
let debugLogs: string[] = [];

function addDebugLog(message: string) {
  const timestamp = new Date().toLocaleTimeString();
  debugLogs.push(`[${timestamp}] ${message}`);
  if (debugLogs.length > 10) debugLogs.shift();
  debugDiv.innerHTML = debugLogs
    .map((log) => `<div class="debug-item">${log}</div>`)
    .join('');
}

// API 関数
function searchGitHubUsers(term: string): Promise<GitHubUser[]> {
  const url = `https://api.github.com/search/users?q=${encodeURIComponent(
    term
  )}&per_page=5`;

  addDebugLog(`Fetch: ${url}`);

  return fetch(url)
    .then((response) => {
      if (!response.ok) {
        throw new Error(`HTTP ${response.status}: ${response.statusText}`);
      }
      return response.json();
    })
    .then((data: GitHubSearchResponse) => {
      addDebugLog(`レスポンス受信: ${data.total_count} 件中 ${data.items.length} 件`);
      return data.items;
    });
}

// UI 更新関数
function showLoading() {
  statusDiv.innerHTML = '<div class="status loading">検索中...</div>';
  resultsDiv.innerHTML = '';
}

function showResults(users: GitHubUser[]) {
  statusDiv.innerHTML = '';

  if (users.length === 0) {
    resultsDiv.innerHTML = '<p>結果が見つかりませんでした</p>';
    return;
  }

  resultsDiv.innerHTML = users
    .map(
      (user) => `
    <div class="user">
      <img src="${user.avatar_url}" alt="${user.login}" />
      <div class="user-info">
        <h3>${user.login}</h3>
        <p><a href="${user.html_url}" target="_blank">プロフィールを見る</a></p>
      </div>
    </div>
  `
    )
    .join('');
}

function showError(message: string) {
  statusDiv.innerHTML = `<div class="status error">エラー: ${message}</div>`;
  resultsDiv.innerHTML = '';
}

function clearAll() {
  statusDiv.innerHTML = '';
  resultsDiv.innerHTML = '';
}

// メインの Observable パイプライン
const searchTerm$ = fromEvent<InputEvent>(searchInput, 'input').pipe(
  map((event) => (event.target as HTMLInputElement).value.trim()),
  startWith(''), // 初期状態
  debounceTime(300),
  distinctUntilChanged(),
  tap((term) => {
    if (term === '') {
      clearAll();
      addDebugLog('検索語クリア');
    }
  }),
  filter((term) => term.length > 0),
  tap((term) => {
    addDebugLog(`検索開始: "${term}"`);
    showLoading();
  }),
  switchMap((term) =>
    from(searchGitHubUsers(term)).pipe(
      tap((users) => addDebugLog(`結果表示: ${users.length}件`)),
      catchError((error) => {
        addDebugLog(`エラー: ${error.message}`);
        showError(error.message);
        return of([]);
      })
    )
  )
);

// 購読開始
searchTerm$.subscribe({
  next: (users) => {
    if (users.length > 0 || searchInput.value.trim() !== '') {
      showResults(users);
    }
  },
  error: (err) => {
    console.error('Unexpected error:', err);
    showError(err.message);
  },
});

addDebugLog('アプリケーション起動');
console.log('GitHub ユーザー検索アプリ起動');
```

---

## 発展課題

### レベル1: 機能追加

1. **最小文字数チェック**
   ```typescript
   filter((term) => term.length >= 3); // 3文字以上
   ```

2. **検索履歴の表示**
   ```typescript
   scan((history, term) => [term, ...history.slice(0, 4)], []);
   ```

3. **結果のページネーション**
   - もっと見るボタン
   - スクロール時の自動読み込み

### レベル2: パフォーマンス改善

1. **キャッシュの実装**
   ```typescript
   const cache = new Map<string, GitHubUser[]>();

   function searchWithCache(term: string): Observable<GitHubUser[]> {
     if (cache.has(term)) {
       return of(cache.get(term)!);
     }
     return from(searchGitHubUsers(term)).pipe(
       tap((users) => cache.set(term, users))
     );
   }
   ```

2. **shareReplay でリクエスト共有**
   ```typescript
   const search$ = searchTerm$.pipe(
     switchMap((term) => /* ... */),
     shareReplay(1)
   );
   ```

### レベル3: 高度な機能

1. **複数 API の結合**
   - GitHub + GitLab を同時検索
   - `merge` または `forkJoin` を使用

2. **オフライン対応**
   - `catchError` でキャッシュにフォールバック

3. **リトライロジック**
   ```typescript
   switchMap((term) =>
     from(searchGitHubUsers(term)).pipe(
       retry(3),
       catchError(/* ... */)
     )
   )
   ```

---

## 学習ポイントまとめ

### 使用したオペレータ

| オペレータ | 役割 |
|-----------|------|
| `fromEvent` | DOM イベントを Observable に |
| `map` | 入力値の抽出と変換 |
| `debounceTime` | 入力の遅延（300ms） |
| `distinctUntilChanged` | 重複除去 |
| `filter` | 空文字の除外 |
| `switchMap` | API 呼び出しと前回のキャンセル |
| `tap` | デバッグとUI更新 |
| `catchError` | エラーハンドリング |
| `startWith` | 初期状態の設定 |

### 実務での応用

このパターンは以下のような場面で活用できます:

- **検索機能** - あらゆる検索ボックス
- **オートコンプリート** - 住所入力、タグ入力
- **フィルタリング** - 商品一覧のフィルタ
- **API 統合** - 外部 API を使った機能

---

**次の課題:**

- [フォーム検証](03-form-validation.md) - combineLatest を使った複雑なロジック
- [リアルタイムダッシュボード](04-realtime-dashboard.md) - WebSocket との統合

[📚 カリキュラムトップに戻る](../../README.md)
