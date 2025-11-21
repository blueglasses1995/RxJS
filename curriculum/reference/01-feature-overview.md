# 機能一覧と分類

RxJS の全機能を体系的に整理したリファレンスです。

## 目次

1. [オペレータの全体像](#オペレータの全体像)
2. [カテゴリ別分類](#カテゴリ別分類)
3. [使用頻度ランキング](#使用頻度ランキング)
4. [学習優先順位](#学習優先順位)

---

## オペレータの全体像

RxJS v8 時点で **101個** のオペレータが存在します。

### 分類の概要

```
生成 (Creation)          27個
変換 (Transformation)    20個
フィルタリング (Filtering) 23個
結合 (Combination)       13個
マルチキャスト (Multicasting) 4個
エラーハンドリング (Error Handling) 4個
ユーティリティ (Utility) 10個
条件/真偽値 (Conditional) 6個
数学/集約 (Mathematical) 4個
```

---

## カテゴリ別分類

### 1. 生成オペレータ (Creation Operators)

**新しい Observable を作成**

#### 基本的な生成

| オペレータ | 説明 | 使用例 |
|-----------|------|--------|
| `of` | 引数から生成 | `of(1, 2, 3)` |
| `from` | 配列/Promise/Iterableから生成 | `from([1, 2, 3])` |
| `range` | 範囲の数値を生成 | `range(1, 10)` |
| `generate` | 状態ベースで生成 | `generate(0, x => x < 10, x => x + 1)` |
| `interval` | 定期的に値を発行 | `interval(1000)` |
| `timer` | 遅延後に発行 | `timer(1000, 500)` |

#### イベントからの生成

| オペレータ | 説明 | 使用例 |
|-----------|------|--------|
| `fromEvent` | DOM イベント | `fromEvent(button, 'click')` |
| `fromEventPattern` | カスタムイベント | `fromEventPattern(addHandler, removeHandler)` |

#### 非同期からの生成

| オペレータ | 説明 | 使用例 |
|-----------|------|--------|
| `ajax` | AJAX リクエスト | `ajax.getJSON('/api/data')` |
| `fromFetch` | Fetch API | `fromFetch('/api/data')` |
| `webSocket` | WebSocket | `webSocket('ws://localhost:8080')` |

#### 結合生成

| オペレータ | 説明 | 使用例 |
|-----------|------|--------|
| `combineLatest` | すべての最新値 | `combineLatest([a$, b$, c$])` |
| `concat` | 順次結合 | `concat(first$, second$)` |
| `merge` | 並行結合 | `merge(a$, b$, c$)` |
| `race` | 最初の発行のみ | `race(a$, b$)` |
| `zip` | ペアリング | `zip(a$, b$)` |
| `forkJoin` | すべて完了後に結合 | `forkJoin([a$, b$, c$])` |
| `partition` | 2つに分割 | `partition(source$, x => x > 10)` |

#### 特殊な生成

| オペレータ | 説明 | 使用例 |
|-----------|------|--------|
| `defer` | 遅延評価 | `defer(() => of(Date.now()))` |
| `throwError` | エラーを発行 | `throwError(() => new Error())` |
| `EMPTY` | 即座に完了 | `EMPTY` |
| `NEVER` | 何も発行しない | `NEVER` |
| `iif` | 条件分岐 | `iif(() => condition, a$, b$)` |

---

### 2. 変換オペレータ (Transformation Operators)

**値を変換**

#### 基本変換

| オペレータ | 説明 | 実務用途 |
|-----------|------|----------|
| `map` | 各値を変換 | データ整形 |
| `mapTo` | 固定値に変換 | イベントを値に変換 |
| `pluck` | プロパティ抽出 | オブジェクトから特定フィールド |
| `scan` | 累積値を計算 | カウンター、合計 |
| `reduce` | 最終的な累積値 | 集計 |

#### フラット化（高階Observable）

| オペレータ | 説明 | 使い分け |
|-----------|------|----------|
| `mergeMap` | 並行実行 | 独立したリクエスト |
| `switchMap` | 最新に切り替え | 検索、オートコンプリート |
| `concatMap` | 順次実行 | 順序が重要な処理 |
| `exhaustMap` | 実行中は無視 | 連打防止 |
| `mergeScan` | scan + mergeMap | 累積 + 非同期 |
| `switchScan` | scan + switchMap | 累積 + 最新優先 |
| `expand` | 再帰的な展開 | ページネーション |

#### バッファリング

| オペレータ | 説明 | 使用例 |
|-----------|------|--------|
| `buffer` | 条件で配列化 | `buffer(clicks$)` |
| `bufferCount` | N個ずつ配列化 | `bufferCount(10)` |
| `bufferTime` | 時間で配列化 | `bufferTime(1000)` |
| `bufferToggle` | 開始/終了で制御 | `bufferToggle(opens$, () => closes$)` |
| `bufferWhen` | 動的に制御 | `bufferWhen(() => interval(1000))` |

#### ウィンドウ

| オペレータ | 説明 | buffer との違い |
|-----------|------|-----------------|
| `window` | Observable の Observable | 配列ではなくストリーム |
| `windowCount` | N個ずつ | メモリ効率的 |
| `windowTime` | 時間で分割 | リアルタイム処理 |
| `windowToggle` | 開始/終了 | 複雑な区切り |
| `windowWhen` | 動的に制御 | 状態依存の分割 |

#### グループ化

| オペレータ | 説明 | 使用例 |
|-----------|------|--------|
| `groupBy` | キーでグループ化 | カテゴリ別処理 |
| `pairwise` | 前後の値をペア化 | 差分計算 |
| `partition` | 条件で分割 | 成功/失敗の分離 |

---

### 3. フィルタリングオペレータ (Filtering Operators)

**値を選択的に通す**

#### 基本フィルタリング

| オペレータ | 説明 | 使用例 |
|-----------|------|--------|
| `filter` | 条件に合う値のみ | `filter(x => x > 10)` |
| `first` | 最初の値 | `first(x => x > 10)` |
| `last` | 最後の値 | `last(x => x > 10)` |
| `take` | 最初のN個 | `take(5)` |
| `takeLast` | 最後のN個 | `takeLast(3)` |
| `takeWhile` | 条件を満たす間 | `takeWhile(x => x < 100)` |
| `takeUntil` | 別のObservableが発火まで | `takeUntil(destroy$)` |
| `skip` | 最初のN個をスキップ | `skip(3)` |
| `skipLast` | 最後のN個をスキップ | `skipLast(2)` |
| `skipWhile` | 条件を満たす間スキップ | `skipWhile(x => x < 10)` |
| `skipUntil` | 別のObservableが発火まで待つ | `skipUntil(ready$)` |

#### 単一値の選択

| オペレータ | 説明 | エラー条件 |
|-----------|------|-----------|
| `single` | 唯一の値 | 複数の値がある場合 |
| `elementAt` | N番目の値 | インデックス範囲外 |
| `find` | 条件に合う最初の値 | 見つからなくても未定義 |
| `findIndex` | 条件に合う最初のインデックス | 見つからなければ-1 |

#### レート制限

| オペレータ | 説明 | 使い分け |
|-----------|------|----------|
| `debounce` | 静かになるまで待つ | 動的な待機時間 |
| `debounceTime` | 指定時間待つ | 検索入力 |
| `throttle` | 最初の値を流す | 動的な間隔 |
| `throttleTime` | 固定間隔で制限 | スクロールイベント |
| `audit` | 最後の値を流す | 動的な間隔 |
| `auditTime` | 固定間隔で最後の値 | リサイズイベント |
| `sample` | 別のObservableで標本化 | 定期的なスナップショット |
| `sampleTime` | 固定間隔で標本化 | モニタリング |

#### 重複除去

| オペレータ | 説明 | 使用例 |
|-----------|------|--------|
| `distinct` | 重複を除去 | `distinct()` |
| `distinctUntilChanged` | 連続する重複を除去 | `distinctUntilChanged()` |
| `distinctUntilKeyChanged` | キーの変更を検出 | `distinctUntilKeyChanged('id')` |

#### その他

| オペレータ | 説明 | 使用例 |
|-----------|------|--------|
| `ignoreElements` | すべての値を無視 | 完了/エラーのみ関心 |
| `isEmpty` | 空かどうか | 存在チェック |

---

### 4. 結合オペレータ (Combination Operators)

**複数のObservableを結合**

| オペレータ | タイミング | 使い分け |
|-----------|-----------|----------|
| `combineLatest` | いずれかが発火 | フォーム検証 |
| `combineLatestAll` | すべて | ネストされた結合 |
| `concat` | 順番に | シーケンシャル処理 |
| `concatAll` | ネストを平坦化（順次） | 順序保証が必要 |
| `merge` | すべて並行 | 複数のイベント統合 |
| `mergeAll` | ネストを平坦化（並行） | 並行処理 |
| `race` | 最初のもの | タイムアウト処理 |
| `zip` | すべて揃ったら | ペアリング |
| `zipAll` | ネストをペアリング | 複雑な同期 |
| `withLatestFrom` | メインに従属 | メインストリーム + 参照値 |
| `startWith` | 初期値を追加 | デフォルト値 |
| `endWith` | 最後に値を追加 | 完了時の処理 |
| `pairwise` | 前後のペア | 差分計算 |

---

### 5. マルチキャストオペレータ (Multicasting Operators)

**Hot Observableへの変換**

| オペレータ | 説明 | 使い分け |
|-----------|------|----------|
| `share` | 自動的に共有 | 基本的なマルチキャスト |
| `shareReplay` | バッファ付き共有 | API結果のキャッシュ |
| `connectable` | 手動制御 | 明示的な開始タイミング |
| `connect` | 接続を開始 | connectableと併用 |

---

### 6. エラーハンドリング (Error Handling Operators)

**エラーの処理と回復**

| オペレータ | 説明 | 使い分け |
|-----------|------|----------|
| `catchError` | エラーを捕捉して回復 | フォールバック |
| `retry` | N回リトライ | 一時的なエラー |
| `retryWhen` | 条件付きリトライ | 指数バックオフ |
| `onErrorResumeNext` | エラーを無視して継続 | ベストエフォート |

---

### 7. ユーティリティオペレータ (Utility Operators)

**副作用とデバッグ**

| オペレータ | 説明 | 使用例 |
|-----------|------|--------|
| `tap` | 副作用（デバッグ） | `tap(x => console.log(x))` |
| `delay` | 遅延 | `delay(1000)` |
| `delayWhen` | 動的な遅延 | `delayWhen(() => timer(1000))` |
| `timeout` | タイムアウト | `timeout(5000)` |
| `timeoutWith` | タイムアウト時の代替 | `timeoutWith(5000, fallback$)` |
| `toArray` | 配列に変換 | `toArray()` |
| `finalize` | 完了/エラー/解除時の処理 | `finalize(() => cleanup())` |
| `observeOn` | 下流のスケジューリング | `observeOn(asyncScheduler)` |
| `subscribeOn` | ソースのスケジューリング | `subscribeOn(asyncScheduler)` |
| `repeat` | N回繰り返し | `repeat(3)` |
| `repeatWhen` | 条件付き繰り返し | `repeatWhen(() => clicks$)` |

---

### 8. 条件/真偽値オペレータ (Conditional Operators)

**条件判定**

| オペレータ | 説明 | 戻り値 |
|-----------|------|--------|
| `defaultIfEmpty` | 空の場合のデフォルト | `T` |
| `every` | すべてが条件を満たすか | `boolean` |
| `find` | 条件に合う最初の値 | `T \| undefined` |
| `findIndex` | 条件に合うインデックス | `number` |
| `isEmpty` | 空かどうか | `boolean` |

---

### 9. 数学/集約オペレータ (Mathematical Operators)

**集計処理**

| オペレータ | 説明 | 使用例 |
|-----------|------|--------|
| `count` | 値の個数 | `count()` |
| `max` | 最大値 | `max()` |
| `min` | 最小値 | `min()` |
| `reduce` | 集約 | `reduce((acc, v) => acc + v, 0)` |

---

## 使用頻度ランキング

### Top 20（実務でよく使うオペレータ）

1. **map** - 値の変換（最重要）
2. **filter** - 条件フィルタ
3. **switchMap** - 検索、API呼び出し
4. **tap** - デバッグ、ログ
5. **catchError** - エラー処理
6. **take** - 数の制限
7. **takeUntil** - 購読解除
8. **debounceTime** - 入力遅延
9. **distinctUntilChanged** - 重複除去
10. **combineLatest** - 複数の状態結合
11. **mergeMap** - 並行リクエスト
12. **of** - 値の生成
13. **from** - 配列/Promise変換
14. **share** - マルチキャスト
15. **shareReplay** - キャッシュ
16. **fromEvent** - DOM イベント
17. **interval** - 定期実行
18. **merge** - イベント統合
19. **concatMap** - 順次処理
20. **scan** - 累積計算

---

## 学習優先順位

### Phase 1: 基礎（必須）

```typescript
// 生成
of, from, fromEvent, interval, timer

// 変換
map, scan

// フィルタリング
filter, take, takeUntil, debounceTime, distinctUntilChanged

// 結合
combineLatest, merge

// ユーティリティ
tap

// エラー
catchError
```

### Phase 2: 実践（推奨）

```typescript
// 変換
switchMap, mergeMap, concatMap

// フィルタリング
first, skip, throttleTime

// 結合
withLatestFrom, startWith, zip

// マルチキャスト
share, shareReplay

// エラー
retry

// ユーティリティ
delay, finalize
```

### Phase 3: 高度（オプション）

```typescript
// 変換
exhaustMap, expand, groupBy, bufferTime, windowTime

// フィルタリング
audit, sample, skipUntil

// 結合
forkJoin, race, concat

// エラー
retryWhen

// ユーティリティ
timeout, observeOn, subscribeOn
```

---

## オペレータ選択ガイド

### ユースケース別

```typescript
// 検索ボックス
input$.pipe(
    debounceTime(300),
    distinctUntilChanged(),
    switchMap(query => api.search(query))
)

// フォーム検証
combineLatest([username$, password$]).pipe(
    map(([username, password]) => validate(username, password))
)

// API リクエスト（独立）
source$.pipe(
    mergeMap(id => api.get(id))
)

// API リクエスト（順序重要）
queue$.pipe(
    concatMap(task => api.process(task))
)

// ボタン連打防止
button$.pipe(
    exhaustMap(() => saveData())
)

// 購読解除
source$.pipe(
    takeUntil(destroy$)
).subscribe()

// スクロールイベント
scroll$.pipe(
    throttleTime(100),
    map(() => window.scrollY)
)

// WebSocket
webSocket('ws://...').pipe(
    retry(3),
    catchError(err => of({ error: err }))
)
```

---

**次のステップ:**

- [生成オペレータ詳細](02-creation-operators.md)
- [変換オペレータ詳細](03-transformation-operators.md)
- [実践ハンズオン](../hands-on/00-setup.md)

[📚 カリキュラムトップに戻る](../../README.md)
