# RxJS 完全学習カリキュラム

## 概要

このカリキュラムは、RxJS（Reactive Extensions for JavaScript）を基礎から実務レベルまで体系的に学習するための包括的な教材です。技術的原理、公式仕様、設計思想、歴史、そして実践的なハンズオン教材を含んでいます。

## カリキュラムの構成

### 📚 基礎編 (basics/)

1. **[歴史と思想](curriculum/basics/01-history-and-philosophy.md)**
   - ReactiveXの起源とRxJSの歴史
   - リアクティブプログラミングの哲学
   - 設計原則とパターン

2. **[技術的原理と仕様](curriculum/basics/02-technical-principles.md)**
   - Observable パターンの仕組み
   - Push vs Pull アーキテクチャ
   - 関数型プログラミングの原則
   - TypeScript型システムとの統合

3. **[コア概念](curriculum/basics/03-core-concepts.md)**
   - Observable（観測可能なもの）
   - Observer（観測者）
   - Subscription（購読）
   - Operators（演算子）
   - Subject（サブジェクト）
   - Scheduler（スケジューラ）

### 🔧 機能詳細編 (reference/)

4. **[機能一覧と分類](curriculum/reference/01-feature-overview.md)**
   - 全機能の体系的分類
   - 使用頻度と重要度

5. **[生成オペレータ詳細](curriculum/reference/02-creation-operators.md)**
   - of, from, interval, timer, range など
   - DOM イベント: fromEvent, ajax, webSocket
   - 全27種の詳細解説

6. **[変換オペレータ詳細](curriculum/reference/03-transformation-operators.md)**
   - map, scan, mergeMap, switchMap など
   - buffer, window 系
   - 実務での使い分け

7. **[フィルタリングオペレータ詳細](curriculum/reference/04-filtering-operators.md)**
   - filter, debounce, throttle, distinctUntilChanged
   - パフォーマンス最適化のテクニック

8. **[結合オペレータ詳細](curriculum/reference/05-combination-operators.md)**
   - combineLatest, merge, concat, zip, forkJoin
   - 複数ストリームの合成パターン

9. **[エラーハンドリング](curriculum/reference/06-error-handling.md)**
   - catchError, retry, retryWhen
   - エラー回復戦略

10. **[マルチキャスト](curriculum/reference/07-multicasting.md)**
    - share, shareReplay, connectable
    - Hot vs Cold Observables

11. **[Subject詳細](curriculum/reference/08-subjects.md)**
    - Subject, BehaviorSubject, ReplaySubject, AsyncSubject
    - 状態管理パターン

12. **[Scheduler詳細](curriculum/reference/09-schedulers.md)**
    - async, asap, queue, animationFrame
    - 並行性制御

13. **[テスティング](curriculum/reference/10-testing.md)**
    - Marble Testing
    - TestScheduler の使い方
    - 実務テスト戦略

### 🚀 実践編 (advanced/)

14. **[デザインパターン](curriculum/advanced/01-design-patterns.md)**
    - State Management パターン
    - Data Flow パターン
    - Error Recovery パターン

15. **[パフォーマンス最適化](curriculum/advanced/02-performance.md)**
    - メモリリーク防止
    - Subscription管理
    - オペレータチェーンの最適化

16. **[実務アーキテクチャ](curriculum/advanced/03-architecture.md)**
    - フロントエンド状態管理
    - API通信パターン
    - リアルタイム通信

### 💻 ハンズオン教材 (hands-on/)

17. **[環境構築](curriculum/hands-on/00-setup.md)**
    - プロジェクトセットアップ
    - 開発ツール設定

18. **[基礎演習](curriculum/hands-on/01-basics-exercises.md)**
    - Observable作成と購読
    - 基本的なオペレータの使用

19. **[実践課題1: リアルタイム検索](curriculum/hands-on/02-realtime-search.md)**
    - debounce, distinctUntilChanged, switchMap
    - API統合

20. **[実践課題2: フォーム検証](curriculum/hands-on/03-form-validation.md)**
    - combineLatest, BehaviorSubject
    - リアクティブフォーム

21. **[実践課題3: リアルタイムダッシュボード](curriculum/hands-on/04-realtime-dashboard.md)**
    - WebSocket, interval
    - データストリーム合成

22. **[実践課題4: ドラッグ&ドロップ](curriculum/hands-on/05-drag-and-drop.md)**
    - fromEvent, merge, takeUntil
    - マウスイベント処理

23. **[実践課題5: 無限スクロール](curriculum/hands-on/06-infinite-scroll.md)**
    - scroll イベント, debounce, mergeMap
    - パフォーマンス最適化

24. **[実践課題6: ポーリングとリトライ](curriculum/hands-on/07-polling-retry.md)**
    - interval, retry, catchError
    - エラーハンドリング

25. **[実践課題7: ステート管理](curriculum/hands-on/08-state-management.md)**
    - BehaviorSubject, scan
    - Fluxパターン実装

26. **[実践課題8: テスト駆動開発](curriculum/hands-on/09-testing-tdd.md)**
    - Marble Testing
    - ユニットテスト戦略

## 学習の進め方

### 初学者向け（1-2ヶ月）

1. 基礎編を順番に学習（1-3）
2. 機能詳細編の生成・変換・フィルタリングオペレータ（5-7）
3. ハンズオン教材の基礎演習と実践課題1-3（18-21）

### 中級者向け（2-4週間）

1. 機能詳細編の結合・エラーハンドリング・マルチキャスト（8-10）
2. 実践編のデザインパターンとパフォーマンス（14-15）
3. ハンズオン教材の実践課題4-6（22-24）

### 上級者向け（1-2週間）

1. 機能詳細編の完全習得（11-13）
2. 実践編の実務アーキテクチャ（16）
3. ハンズオン教材の実践課題7-8（25-26）

## 各ドキュメントの特徴

- **技術的原理**: 動作原理を深く理解
- **公式仕様**: 標準化された用語と概念
- **実務パターン**: 現場で使える実践的知識
- **コード例**: すぐに試せる実装サンプル
- **ハンズオン**: 段階的な実装演習

## 前提知識

- JavaScript ES6+ の基礎知識
- TypeScript の基本的な理解（型、インターフェース）
- 非同期処理の概念（Promise、async/await）
- DOM イベントの基礎

## 推奨学習ツール

- **Code Editor**: Visual Studio Code
- **Node.js**: v18以上
- **Package Manager**: npm または yarn
- **Browser**: Chrome DevTools

## 参考リソース

- [公式ドキュメント](https://rxjs.dev/)
- [RxJS GitHub](https://github.com/ReactiveX/rxjs)
- [ReactiveX](http://reactivex.io/)
- [Learn RxJS](https://www.learnrxjs.io/)

## ライセンス

このカリキュラムは教育目的で作成されています。

---

**学習を始める準備はできましたか？**

[👉 歴史と思想から始める](curriculum/basics/01-history-and-philosophy.md)

[👉 すぐにコードを書きたい方はハンズオンへ](curriculum/hands-on/00-setup.md)
