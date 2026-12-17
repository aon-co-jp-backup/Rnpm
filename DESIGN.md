# Rnpm design / 設計案

## Catalog and resolution / カタログと依存解決

Keep upstream identity separate from the Rust implementation. Index each source by registry, scope, name, exact release and digest. Record its license, dependencies, supported targets, exported symbols, test evidence and reviewer. Track native, SSR, browser WASM and browser JS capabilities independently.

配布元、スコープ、名前、確定版、ダイジェストで原典を特定し、Rust 実装とは別に管理します。ライセンス、依存関係、対象環境、公開シンボル、試験記録、レビュー担当を残し、ネイティブ、SSR、ブラウザー WASM、ブラウザー JS の対応を個別に記録します。

Resolve the target before selecting a package. Reject incompatible peer ranges or missing capabilities with a dependency path. Lock each source and port digest, target, features and toolchain. An offline replay must select the same graph or report missing artifacts.

対象環境を先に確定し、peer 依存の範囲が両立しない場合や必要機能がない場合は依存経路を示します。原典と移植版のダイジェスト、対象、機能、ツールチェーンを固定します。オフライン再現時は同じ依存グラフを選ぶか、不足物を報告します。

## Example decision / 判断例

An editor requires the DOM. A server-only build must explain the missing capability. If a team approves an adapter, isolate it behind RTypeScript declarations and validate events at runtime. For dragging, benchmark the island against SSR using p95 input latency, dropped frames and transferred bytes. Keep React and Vue out of the default runtime.

DOM 必須のエディターをサーバー専用構成で選んだら不足機能を説明します。チームがアダプターを承認した場合は RTypeScript の型宣言で境界を定め、イベントを実行時検証します。ドラッグでは入力遅延の95パーセンタイル、フレーム落ち、転送量を SSR と Island で比較します。標準実行環境に React や Vue は組み込みません。

## Open decisions / 未決事項

Compare exact pins with range solving, local snapshots with a shared registry, and Rust-only ports with reviewed adapters. Test scoped names, optional dependencies, peer conflicts and platform-specific exports before defining a compatibility level.

完全固定と範囲解決、ローカルスナップショットと共有レジストリ、Rust 限定移植と審査済みアダプターを比較します。スコープ名、任意依存、peer 競合、環境別エクスポートを試してから互換範囲を定めます。

## Open choice / 未決の選択肢

Rust ports give control over dependencies but require ongoing parity work. Typed JS adapters preserve browser features but introduce a second runtime.

Rust 移植は依存を管理しやすい分、互換性維持に工数がかかります。型付き JS アダプターはブラウザー機能を活用できますが実行環境が増えます。

**Trial proposal / 試行案**

Keep the package service native. Compare Rust forms and an isolated editor adapter on accessibility, transfer size and update effort before allowing exceptions.

管理サービスはネイティブのまま、Rust フォームと隔離したエディター連携で操作性、転送量、更新工数を比較して例外の可否を決めます。
