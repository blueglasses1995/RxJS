# 技術的原理と仕様

## 目次

1. [Observable パターンの仕組み](#observable-パターンの仕組み)
2. [Push vs Pull アーキテクチャ](#push-vs-pull-アーキテクチャ)
3. [関数型プログラミングの原則](#関数型プログラミングの原則)
4. [TypeScript 型システムとの統合](#typescript-型システムとの統合)
5. [実行モデルとライフサイクル](#実行モデルとライフサイクル)
6. [メモリ管理とリソースクリーンアップ](#メモリ管理とリソースクリーンアップ)

---

## Observable パターンの仕組み

### Observable の本質

Observable は、**時間軸上に展開されるデータのコレクション**です。

```typescript
// 配列 (空間上のコレクション)
const array = [1, 2, 3, 4, 5];

// Observable (時間軸上のコレクション)
const observable$ = new Observable(subscriber => {
    subscriber.next(1);
    subscriber.next(2);
    subscriber.next(3);
    subscriber.next(4);
    subscriber.next(5);
    subscriber.complete();
});
```

### Observable の構成要素

```typescript
interface Observable<T> {
    subscribe(observer: Observer<T>): Subscription;
}

interface Observer<T> {
    next: (value: T) => void;      // 値の通知
    error: (err: any) => void;      // エラーの通知
    complete: () => void;           // 完了の通知
}

interface Subscription {
    unsubscribe(): void;            // 購読の解除
}
```

### 内部動作の詳細

```typescript
class Observable<T> {
    constructor(
        private _subscribe: (subscriber: Subscriber<T>) => TeardownLogic
    ) {}

    subscribe(observerOrNext?: Partial<Observer<T>> | ((value: T) => void)): Subscription {
        // 1. Observer を正規化
        const observer = normalizeObserver(observerOrNext);

        // 2. Subscriber を作成
        const subscriber = new Subscriber(observer);

        // 3. subscribe 関数を実行
        const teardown = this._subscribe(subscriber);

        // 4. Subscription を返す
        subscriber.add(teardown);
        return subscriber;
    }
}
```

### 実行フロー

```
[Observable 定義]
       ↓
[subscribe() 呼び出し]
       ↓
[Subscriber 作成]
       ↓
[_subscribe 関数実行]
       ↓
[next/error/complete 呼び出し]
       ↓
[Observer のコールバック実行]
       ↓
[unsubscribe() でクリーンアップ]
```

### 具体例: 内部実装の理解

```typescript
// カスタム Observable を作成
const customObservable$ = new Observable<number>(subscriber => {
    console.log('1. Observable 実行開始');

    // 同期的に値を発行
    subscriber.next(1);
    subscriber.next(2);

    // 非同期で値を発行
    const timerId = setTimeout(() => {
        console.log('3. タイマーからの発行');
        subscriber.next(3);
        subscriber.complete();
    }, 1000);

    // クリーンアップ関数を返す
    return () => {
        console.log('4. クリーンアップ');
        clearTimeout(timerId);
    };
});

console.log('0. subscribe 前');

const subscription = customObservable$.subscribe({
    next: value => console.log(`2. 受信: ${value}`),
    complete: () => console.log('5. 完了')
});

// 出力:
// 0. subscribe 前
// 1. Observable 実行開始
// 2. 受信: 1
// 2. 受信: 2
// 3. タイマーからの発行
// 2. 受信: 3
// 5. 完了
// 4. クリーンアップ
```

---

## Push vs Pull アーキテクチャ

### Pull システム (従来のプログラミング)

**消費者（Consumer）がデータの流れを制御**

```typescript
// Iterator パターン (Pull)
const iterator = [1, 2, 3, 4, 5][Symbol.iterator]();

// 消費者が能動的にデータを取得
console.log(iterator.next().value); // 1
console.log(iterator.next().value); // 2
// 消費者のペースで処理

// 関数も Pull
function getData() {
    return expensiveComputation(); // 呼び出し時に実行
}

const result = getData(); // 消費者が制御
```

### Push システム (RxJS)

**生産者（Producer）がデータの流れを制御**

```typescript
// Observable パターン (Push)
const observable$ = new Observable(subscriber => {
    subscriber.next(1);    // 生産者が能動的に送信
    subscriber.next(2);
    subscriber.next(3);
    // 生産者のペースで送信
});

// 消費者は受動的に受け取る
observable$.subscribe(value => console.log(value));
```

### 比較表

|  | Pull | Push |
|--|------|------|
| **誰が制御するか** | Consumer | Producer |
| **データ取得** | 同期的 | 非同期的 |
| **例** | 関数、Iterator | Promise、Observable |
| **タイミング** | 消費者が決める | 生産者が決める |

```typescript
// Pull: 関数
function getValue(): number {
    return 42; // 呼ばれたら即座に返す
}
const value = getValue(); // 消費者が呼び出しタイミングを制御

// Pull: Iterator
const iter = [1, 2, 3][Symbol.iterator]();
iter.next(); // 消費者が次の値を要求

// Push: Promise (単一の値)
const promise = new Promise(resolve => {
    setTimeout(() => resolve(42), 1000); // 生産者が決めたタイミングで解決
});
promise.then(value => console.log(value)); // 消費者は待つだけ

// Push: Observable (複数の値)
const observable = interval(1000); // 生産者が1秒ごとに発行
observable.subscribe(value => console.log(value)); // 消費者は受け取るだけ
```

### 値の数による分類

|  | Single | Multiple |
|--|--------|----------|
| **Pull** | Function | Iterator |
| **Push** | Promise | Observable |

```typescript
// Pull + Single = Function
function getUser(): User { return user; }

// Pull + Multiple = Iterator
function* getUsers(): Iterator<User> {
    yield user1;
    yield user2;
}

// Push + Single = Promise
const user: Promise<User> = fetch('/api/user').then(r => r.json());

// Push + Multiple = Observable
const users$: Observable<User> = interval(1000).pipe(
    map(i => fetchUser(i))
);
```

---

## 関数型プログラミングの原則

### 1. 純粋関数 (Pure Functions)

**定義**: 同じ入力に対して常に同じ出力を返し、副作用がない関数

```typescript
// ❌ 不純関数（副作用あり）
let externalState = 0;
function impure(x: number): number {
    externalState++; // 外部状態を変更
    return x + externalState;
}

// ✅ 純粋関数
function pure(x: number): number {
    return x * 2; // 引数のみに依存、外部状態を変更しない
}

// RxJS での適用
source$.pipe(
    map(x => x * 2),           // ✅ 純粋
    filter(x => x > 10)        // ✅ 純粋
);

// アンチパターン
source$.pipe(
    map(x => {
        externalArray.push(x); // ❌ 副作用
        return x;
    })
);
```

### 2. 不変性 (Immutability)

**データを変更せず、新しいデータを作成**

```typescript
// ❌ ミュータブル（変更可能）
const data = [1, 2, 3];
data.push(4); // 元の配列を変更

// ✅ イミュータブル（不変）
const data = [1, 2, 3];
const newData = [...data, 4]; // 新しい配列を作成

// RxJS での適用
interface State {
    count: number;
    items: string[];
}

const state$ = new BehaviorSubject<State>({
    count: 0,
    items: []
});

// ❌ 状態を直接変更
state$.subscribe(state => {
    state.count++; // 危険！
});

// ✅ 新しい状態を作成
state$.pipe(
    map(state => ({
        ...state,
        count: state.count + 1
    }))
);
```

### 3. 関数合成 (Function Composition)

**小さな関数を組み合わせて大きな関数を作る**

```typescript
// 基本的な関数合成
const double = (x: number) => x * 2;
const increment = (x: number) => x + 1;
const square = (x: number) => x * x;

// 手動合成
const result = square(increment(double(5))); // 121

// RxJS では pipe で合成
const transform = pipe(
    map(double),
    map(increment),
    map(square)
);

source$.pipe(
    map(double),
    map(increment),
    map(square)
).subscribe(console.log);

// カスタムオペレータで再利用
const doubleIncrementSquare = <T>() => pipe(
    map((x: number) => x * 2),
    map(x => x + 1),
    map(x => x * x)
);

source$.pipe(
    doubleIncrementSquare()
).subscribe();
```

### 4. 高階関数 (Higher-Order Functions)

**関数を引数に取るか、関数を返す関数**

```typescript
// 高階関数の例
const multiplyBy = (factor: number) => (x: number) => x * factor;

const double = multiplyBy(2);
const triple = multiplyBy(3);

console.log(double(5)); // 10
console.log(triple(5)); // 15

// RxJS オペレータは高階関数
map<T, R>(project: (value: T) => R): OperatorFunction<T, R>

// 使用例
source$.pipe(
    map(x => x * 2) // project 関数を渡す
);

// mergeMap は Observable を返す関数を取る（高階Observable）
source$.pipe(
    mergeMap(id => http.get(`/api/users/${id}`))
);
```

### 5. 遅延評価 (Lazy Evaluation)

**必要になるまで計算を遅延**

```typescript
// 即時評価（Eager）
const eagerArray = [1, 2, 3, 4, 5]
    .map(x => {
        console.log(`map: ${x}`);
        return x * 2;
    })
    .filter(x => {
        console.log(`filter: ${x}`);
        return x > 5;
    });
// すぐにすべての要素が処理される

// 遅延評価（Lazy）
const lazy$ = from([1, 2, 3, 4, 5]).pipe(
    map(x => {
        console.log(`map: ${x}`);
        return x * 2;
    }),
    filter(x => {
        console.log(`filter: ${x}`);
        return x > 5;
    })
);
// ここでは何も実行されない

lazy$.subscribe(); // subscribe 時に初めて実行される
```

---

## TypeScript 型システムとの統合

### 基本的な型定義

```typescript
// Observable の型パラメータ
const numbers$: Observable<number> = of(1, 2, 3);
const strings$: Observable<string> = of('a', 'b', 'c');

// 型推論
const result$ = numbers$.pipe(
    map(n => n * 2),           // Observable<number>
    map(n => n.toString())     // Observable<string>
);
```

### オペレータの型変換

```typescript
// 型が変換されていく
const pipeline$ = source$.pipe(
    map((x: number) => x * 2),        // Observable<number>
    map(x => ({ value: x })),          // Observable<{ value: number }>
    map(obj => obj.value.toString())   // Observable<string>
);

// 型安全性
source$.pipe(
    map((x: number) => x * 2),
    map(x => x.toUpperCase()) // ❌ コンパイルエラー: number に toUpperCase はない
);
```

### ジェネリック型の活用

```typescript
// カスタムオペレータの型定義
function filterByType<T, S extends T>(
    type: new (...args: any[]) => S
): OperatorFunction<T, S> {
    return filter((value: T): value is S => value instanceof type);
}

// 使用例
class User { name: string; }
class Admin extends User { role: string; }

const users$ = new Observable<User | Admin>();

const admins$: Observable<Admin> = users$.pipe(
    filterByType(Admin) // 型が Admin に絞り込まれる
);
```

### 型ガードとの統合

```typescript
interface Cat { meow: () => void; }
interface Dog { bark: () => void; }

type Animal = Cat | Dog;

function isCat(animal: Animal): animal is Cat {
    return 'meow' in animal;
}

const animals$ = new Observable<Animal>();

const cats$: Observable<Cat> = animals$.pipe(
    filter(isCat) // 型が Cat に絞り込まれる
);

cats$.subscribe(cat => {
    cat.meow(); // ✅ 型安全
    // cat.bark(); // ❌ コンパイルエラー
});
```

### Union型と Nullable型

```typescript
// Union 型
const mixed$ = new Observable<string | number>();

mixed$.pipe(
    map(value => {
        if (typeof value === 'string') {
            return value.toUpperCase(); // string
        } else {
            return value * 2;           // number
        }
    })
);

// Nullable 型の扱い
const nullable$ = new Observable<string | null>();

const nonNull$: Observable<string> = nullable$.pipe(
    filter((value): value is string => value !== null)
);
```

---

## 実行モデルとライフサイクル

### Observable のライフサイクル

```
[作成] → [購読] → [実行] → [完了/エラー/解除] → [クリーンアップ]
```

```typescript
const lifecycle$ = new Observable(subscriber => {
    console.log('1. 実行開始（subscribe時）');

    subscriber.next('2. 値の発行');

    const timer = setTimeout(() => {
        subscriber.next('3. 非同期の値');
        subscriber.complete();
        console.log('4. 完了');
    }, 1000);

    // Teardown ロジック
    return () => {
        console.log('5. クリーンアップ');
        clearTimeout(timer);
    };
});

// 購読
const subscription = lifecycle$.subscribe({
    next: value => console.log(value),
    complete: () => console.log('完了通知を受信')
});

// 必要に応じて解除
// subscription.unsubscribe(); // これを呼ぶと "5. クリーンアップ" が実行される
```

### 同期 vs 非同期実行

```typescript
// 同期 Observable
const sync$ = of(1, 2, 3);

console.log('Before subscribe');
sync$.subscribe(value => console.log(value));
console.log('After subscribe');

// 出力:
// Before subscribe
// 1
// 2
// 3
// After subscribe

// 非同期 Observable
const async$ = interval(100).pipe(take(3));

console.log('Before subscribe');
async$.subscribe(value => console.log(value));
console.log('After subscribe');

// 出力:
// Before subscribe
// After subscribe
// 0 (100ms後)
// 1 (200ms後)
// 2 (300ms後)
```

### Scheduler による制御

```typescript
// デフォルト（同期）
of(1, 2, 3).subscribe(console.log);

// asyncScheduler で非同期化
of(1, 2, 3, asyncScheduler).subscribe(console.log);

// 明示的なスケジューリング
source$.pipe(
    observeOn(asyncScheduler)  // この後のオペレータは非同期実行
).subscribe();
```

---

## メモリ管理とリソースクリーンアップ

### メモリリークの危険性

```typescript
// ❌ メモリリーク: unsubscribe しない
component.onInit = () => {
    interval(1000).subscribe(value => {
        console.log(value);
    });
    // コンポーネントが破棄されてもタイマーは動き続ける
};

// ✅ 適切なクリーンアップ
component.onInit = () => {
    this.subscription = interval(1000).subscribe(value => {
        console.log(value);
    });
};

component.onDestroy = () => {
    this.subscription.unsubscribe(); // リソース解放
};
```

### Subscription の管理パターン

#### 1. 個別管理

```typescript
class Component {
    private sub1: Subscription;
    private sub2: Subscription;

    onInit() {
        this.sub1 = source1$.subscribe();
        this.sub2 = source2$.subscribe();
    }

    onDestroy() {
        this.sub1.unsubscribe();
        this.sub2.unsubscribe();
    }
}
```

#### 2. 統合管理

```typescript
class Component {
    private subscriptions = new Subscription();

    onInit() {
        this.subscriptions.add(source1$.subscribe());
        this.subscriptions.add(source2$.subscribe());
    }

    onDestroy() {
        this.subscriptions.unsubscribe(); // 一括解除
    }
}
```

#### 3. takeUntil パターン

```typescript
class Component {
    private destroy$ = new Subject<void>();

    onInit() {
        source1$.pipe(
            takeUntil(this.destroy$)
        ).subscribe();

        source2$.pipe(
            takeUntil(this.destroy$)
        ).subscribe();
    }

    onDestroy() {
        this.destroy$.next();
        this.destroy$.complete();
    }
}
```

### 自動的なクリーンアップ

```typescript
// complete や error で自動的にクリーンアップされる
const auto$ = new Observable(subscriber => {
    const timer = setTimeout(() => {
        subscriber.next('value');
        subscriber.complete(); // ここで自動的にクリーンアップ
    }, 1000);

    return () => clearTimeout(timer);
});

auto$.subscribe(); // unsubscribe しなくても OK（complete されるため）

// 永続的な Observable は明示的な unsubscribe が必要
interval(1000).subscribe(); // ❌ これは永遠に動く
```

---

## まとめ

### 技術的原理のポイント

1. **Observable = 遅延評価される値のコレクション**
   - subscribe されるまで実行されない
   - 各購読は独立した実行

2. **Push アーキテクチャ**
   - 生産者がデータフローを制御
   - 非同期処理に最適

3. **関数型プログラミング**
   - 純粋関数、不変性、関数合成
   - 予測可能で testable なコード

4. **TypeScript 統合**
   - 完全な型安全性
   - コンパイル時のエラー検出

5. **適切なリソース管理**
   - unsubscribe でメモリリーク防止
   - Subscription の適切な管理

---

**次のステップ:**

- [コア概念](03-core-concepts.md) - Observable, Operators, Subject の詳細
- [機能一覧](../reference/01-feature-overview.md) - 全オペレータの体系的理解

[📚 カリキュラムトップに戻る](../../README.md)
