# コア概念

RxJS の6つの基本概念を詳しく学びます。

## 目次

1. [Observable（観測可能なもの)](#observable)
2. [Observer（観測者）](#observer)
3. [Subscription（購読）](#subscription)
4. [Operators（演算子）](#operators)
5. [Subject（サブジェクト）](#subject)
6. [Scheduler（スケジューラ）](#scheduler)

---

## Observable

### 定義

Observable は、**時間をかけて複数の値を供給する遅延評価されるコレクション**です。

### 作成方法

```typescript
// 1. コンストラクタから作成
const observable$ = new Observable<number>(subscriber => {
    subscriber.next(1);
    subscriber.next(2);
    subscriber.next(3);
    setTimeout(() => {
        subscriber.next(4);
        subscriber.complete();
    }, 1000);
});

// 2. 生成関数から作成
const fromArray$ = from([1, 2, 3, 4]);
const fromValue$ = of(1, 2, 3, 4);
const interval$ = interval(1000);
const timer$ = timer(1000, 500);

// 3. イベントから作成
const clicks$ = fromEvent(document, 'click');
const resize$ = fromEvent(window, 'resize');
```

### Cold vs Hot Observable

#### Cold Observable

**各購読が独立した実行を開始**

```typescript
// Cold: 各購読者に独自のデータストリーム
const cold$ = new Observable(subscriber => {
    console.log('実行開始');
    subscriber.next(Math.random());
});

cold$.subscribe(value => console.log('A:', value));
cold$.subscribe(value => console.log('B:', value));

// 出力:
// 実行開始
// A: 0.123...
// 実行開始
// B: 0.456...  ← 異なる値
```

#### Hot Observable

**すべての購読者が同じ実行を共有**

```typescript
// Hot: すべての購読者が同じストリームを共有
const clicks$ = fromEvent(document, 'click');

clicks$.subscribe(() => console.log('A clicked'));
clicks$.subscribe(() => console.log('B clicked'));

// クリックすると両方のログが出る
```

### Unicast vs Multicast

```typescript
// Unicast（デフォルト）
const source$ = interval(1000);
source$.subscribe(v => console.log('A:', v));
setTimeout(() => {
    source$.subscribe(v => console.log('B:', v)); // 独立したタイマー
}, 2500);

// Multicast（共有）
const shared$ = interval(1000).pipe(share());
shared$.subscribe(v => console.log('A:', v));
setTimeout(() => {
    shared$.subscribe(v => console.log('B:', v)); // 同じタイマー
}, 2500);
```

---

## Observer

### 定義

Observer は、Observable によって配信される値を消費するコールバックのコレクションです。

### インターフェース

```typescript
interface Observer<T> {
    next: (value: T) => void;       // 値の受信
    error?: (err: any) => void;     // エラーの受信
    complete?: () => void;          // 完了の通知
}
```

### 使用方法

```typescript
const observable$ = of(1, 2, 3);

// 1. 完全な Observer
observable$.subscribe({
    next: value => console.log('値:', value),
    error: err => console.error('エラー:', err),
    complete: () => console.log('完了')
});

// 2. next のみ
observable$.subscribe(value => console.log(value));

// 3. next と error
observable$.subscribe(
    value => console.log(value),
    err => console.error(err)
);

// 4. next, error, complete
observable$.subscribe(
    value => console.log(value),
    err => console.error(err),
    () => console.log('完了')
);
```

### 通知の契約

Observable は以下の契約を守ります:

```
next*(error|complete)?
```

- **next**: 0回以上の値の通知
- **error または complete**: 最大1回（どちらか一方）
- **error または complete の後は next は来ない**

```typescript
// ✅ 正しい
subscriber.next(1);
subscriber.next(2);
subscriber.complete();
// この後 next は呼ばれない

// ❌ 間違い
subscriber.next(1);
subscriber.complete();
subscriber.next(2); // complete の後に next は無効
```

---

## Subscription

### 定義

Subscription は、Observable の実行を表し、主に実行をキャンセルするために使用されます。

### 基本的な使用

```typescript
const subscription = observable$.subscribe(
    value => console.log(value)
);

// 購読を解除
subscription.unsubscribe();
```

### Subscription の統合

```typescript
const sub1 = interval(100).subscribe(v => console.log('A:', v));
const sub2 = interval(100).subscribe(v => console.log('B:', v));

// 個別に解除
sub1.unsubscribe();
sub2.unsubscribe();

// または統合して一括解除
const mainSub = new Subscription();
mainSub.add(sub1);
mainSub.add(sub2);

mainSub.unsubscribe(); // 一括で解除
```

### 自動的な解除

```typescript
// complete でリソースが自動解放される
const auto$ = of(1, 2, 3);
auto$.subscribe(v => console.log(v));
// complete されるので unsubscribe 不要

// エラーでも自動解放される
const error$ = throwError(() => new Error('エラー'));
error$.subscribe({
    error: err => console.error(err)
});
// エラーが発生したので unsubscribe 不要

// 無限ストリームは明示的な unsubscribe が必要
const infinite$ = interval(1000);
const sub = infinite$.subscribe(v => console.log(v));
// sub.unsubscribe() を呼ぶ必要がある
```

---

## Operators

### 定義

Operators は、Observable を取り、新しい Observable を返す **純粋関数** です。

### オペレータの種類

#### 1. Pipeable Operators

```typescript
// pipe() メソッドで使用
source$.pipe(
    map(x => x * 2),
    filter(x => x > 10),
    take(5)
).subscribe();
```

#### 2. Creation Operators

```typescript
// Observable を作成する関数
const obs1$ = of(1, 2, 3);
const obs2$ = from([1, 2, 3]);
const obs3$ = interval(1000);
const obs4$ = fromEvent(button, 'click');
```

### カテゴリ別オペレータ

#### 変換 (Transformation)

```typescript
// map: 値を変換
of(1, 2, 3).pipe(
    map(x => x * 10)
); // 10, 20, 30

// scan: 累積値を計算（reduce のストリーム版）
of(1, 2, 3).pipe(
    scan((acc, curr) => acc + curr, 0)
); // 1, 3, 6
```

#### フィルタリング (Filtering)

```typescript
// filter: 条件に合う値のみ
of(1, 2, 3, 4, 5).pipe(
    filter(x => x % 2 === 0)
); // 2, 4

// take: 最初のN個
of(1, 2, 3, 4, 5).pipe(
    take(3)
); // 1, 2, 3

// debounceTime: 指定時間待つ
input$.pipe(
    debounceTime(300)
); // 300ms入力がないと値を流す
```

#### 結合 (Combination)

```typescript
// merge: 複数のObservableを統合
merge(obs1$, obs2$, obs3$);

// combineLatest: すべての最新値を組み合わせ
combineLatest([name$, age$]).pipe(
    map(([name, age]) => ({ name, age }))
);

// concat: 順番に実行
concat(first$, second$, third$);
```

#### 高階Observable (Higher-order)

```typescript
// mergeMap: 並行実行
source$.pipe(
    mergeMap(id => http.get(`/api/user/${id}`))
);

// switchMap: 最新のものに切り替え
searchTerm$.pipe(
    switchMap(term => api.search(term))
);

// concatMap: 順次実行
queue$.pipe(
    concatMap(task => processTask(task))
);

// exhaustMap: 実行中は無視
button$.pipe(
    exhaustMap(() => saveData())
);
```

### カスタムオペレータ

```typescript
// カスタムオペレータを作成
function multiplyBy(multiplier: number): OperatorFunction<number, number> {
    return pipe(
        map(value => value * multiplier)
    );
}

// 使用
source$.pipe(
    multiplyBy(10)
).subscribe();

// より複雑なカスタムオペレータ
function logWithLabel<T>(label: string): MonoTypeOperatorFunction<T> {
    return tap({
        next: value => console.log(`${label}:`, value),
        error: err => console.error(`${label} ERROR:`, err),
        complete: () => console.log(`${label} COMPLETE`)
    });
}

source$.pipe(
    logWithLabel('API Response')
).subscribe();
```

---

## Subject

### 定義

Subject は、**Observable であり Observer でもある**特殊な型です。マルチキャストが可能です。

### 基本的な Subject

```typescript
const subject = new Subject<number>();

// Observer として使用（値を送信）
subject.next(1);
subject.next(2);

// Observable として使用（購読）
subject.subscribe(v => console.log('A:', v));
subject.subscribe(v => console.log('B:', v));

subject.next(3); // 両方の購読者に届く
// A: 3
// B: 3
```

### マルチキャスト

```typescript
// Cold Observable を Hot に変換
const source$ = interval(1000);
const subject = new Subject();

source$.subscribe(subject); // Subject に値を流す

// 複数の購読者が同じストリームを共有
subject.subscribe(v => console.log('A:', v));
subject.subscribe(v => console.log('B:', v));
```

### BehaviorSubject

**現在の値を保持し、購読時に即座に発行**

```typescript
const subject = new BehaviorSubject(0); // 初期値が必要

subject.subscribe(v => console.log('A:', v)); // すぐに 0 を受信

subject.next(1);
subject.next(2);

subject.subscribe(v => console.log('B:', v)); // すぐに 2 を受信

// 現在の値を取得
console.log(subject.value); // 2
```

**使用例: 状態管理**

```typescript
interface AppState {
    user: User | null;
    theme: 'light' | 'dark';
}

const state$ = new BehaviorSubject<AppState>({
    user: null,
    theme: 'light'
});

// コンポーネントが購読すると現在の状態をすぐに受信
state$.subscribe(state => {
    updateUI(state);
});

// 状態を更新
state$.next({
    ...state$.value,
    user: currentUser
});
```

### ReplaySubject

**過去のN個の値をバッファし、新規購読者に再送**

```typescript
const subject = new ReplaySubject(3); // 最新3個をバッファ

subject.next(1);
subject.next(2);
subject.next(3);
subject.next(4);

// 購読時に過去3個の値を受信
subject.subscribe(v => console.log('A:', v));
// A: 2
// A: 3
// A: 4
```

**時間ウィンドウ指定**

```typescript
const subject = new ReplaySubject(100, 500); // 500ms以内の最新100個

subject.next(1);
setTimeout(() => subject.next(2), 200);
setTimeout(() => subject.next(3), 400);
setTimeout(() => {
    subject.subscribe(v => console.log(v)); // 2, 3 を受信（1は500ms以上前）
}, 600);
```

### AsyncSubject

**完了時に最後の値のみを発行**

```typescript
const subject = new AsyncSubject();

subject.subscribe(v => console.log('A:', v));

subject.next(1);
subject.next(2);
subject.next(3);
subject.complete(); // ここで初めて値が発行される

// A: 3（最後の値のみ）

// 完了後の購読者も最後の値を受信
subject.subscribe(v => console.log('B:', v));
// B: 3
```

**使用例: Promise のような動作**

```typescript
function fetchData(): AsyncSubject<Data> {
    const subject = new AsyncSubject<Data>();

    fetch('/api/data')
        .then(response => response.json())
        .then(data => {
            subject.next(data);
            subject.complete();
        })
        .catch(err => subject.error(err));

    return subject;
}

const data$ = fetchData();
data$.subscribe(data => console.log(data)); // データを1回だけ受信
```

---

## Scheduler

### 定義

Scheduler は、**いつ、どのように Observable が値を発行するかを制御**します。

### スケジューラの種類

#### 1. asyncScheduler

```typescript
// setTimeout ベース（マクロタスク）
of(1, 2, 3, asyncScheduler).subscribe(console.log);

console.log('同期コード');

// 出力:
// 同期コード
// 1
// 2
// 3
```

#### 2. asapScheduler

```typescript
// Promise ベース（マイクロタスク）
of(1, 2, 3, asapScheduler).subscribe(console.log);

console.log('同期コード');

// 出力:
// 同期コード
// 1
// 2
// 3
```

#### 3. queueScheduler

```typescript
// 同期キュー（再帰防止）
of(1, 2, 3, queueScheduler).subscribe(console.log);
```

#### 4. animationFrameScheduler

```typescript
// requestAnimationFrame ベース
interval(0, animationFrameScheduler).pipe(
    map(() => Date.now()),
    take(10)
).subscribe(time => {
    // 約60FPSでアニメーション
});
```

### オペレータでの使用

```typescript
// observeOn: 下流のスケジューリング
source$.pipe(
    map(x => x * 2),
    observeOn(asyncScheduler), // ここから非同期
    map(x => x + 1)
).subscribe();

// subscribeOn: 購読のスケジューリング
source$.pipe(
    subscribeOn(asyncScheduler) // ソース自体を非同期化
).subscribe();
```

### テストでの使用

```typescript
import { TestScheduler } from 'rxjs/testing';

const scheduler = new TestScheduler((actual, expected) => {
    expect(actual).toEqual(expected);
});

scheduler.run(({ cold, expectObservable }) => {
    const source$ = cold('--a--b--c--|');
    const expected =     '--a--b--c--|';

    expectObservable(source$).toBe(expected);
});
```

---

## まとめ

### 6つのコア概念の関係

```
Observable
    ↓ subscribe
Observer
    ↓ 実行中
Subscription
    ↓ 変換
Operators
    ↓ 共有
Subject
    ↓ 制御
Scheduler
```

### 実務での使い分け

| 概念 | 使用場面 |
|------|----------|
| **Observable** | データソース、イベント |
| **Observer** | データの消費、副作用 |
| **Subscription** | リソース管理 |
| **Operators** | データ変換、フロー制御 |
| **Subject** | 状態管理、マルチキャスト |
| **Scheduler** | タイミング制御、テスト |

---

**次のステップ:**

- [機能一覧](../reference/01-feature-overview.md) - 全オペレータの詳細
- [ハンズオン](../hands-on/00-setup.md) - 実践的な演習

[📚 カリキュラムトップに戻る](../../README.md)
