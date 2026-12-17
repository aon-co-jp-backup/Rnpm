# Port review / 移植手順案

1. Pin the source and verify redistribution terms. Inventory exports, DOM use, native modules and install scripts without executing them. / 原典を固定し再配布条件を確認します。公開機能、DOM、ネイティブ依存、インストールスクリプトは実行せずに調査します。
2. Capture observable behavior in isolated fixtures. For a modal, cover keyboard opening, Escape, focus return and repeated mounting. / 隔離した例で挙動を記録します。モーダルではキー操作、Escape、フォーカス復帰、再配置を試します。
3. Let AI propose a minimal diff and missing tests. Compare output, errors and resource use with the pinned upstream. Record unsupported behavior explicitly. / AI に差分と不足テストを提案させ、原典と出力、エラー、資源使用量を比較します。未対応の挙動を明記します。
4. Review the lockfile and downstream builds. On regression restore the prior approved snapshot and repeat the fixtures. / ロックファイルと利用側ビルドを確認し、退行時は直前の承認済みスナップショットに戻して再検証します。

## Open choice / 未決の選択肢

Rust ports give control over dependencies but require ongoing parity work. Typed JS adapters preserve browser features but introduce a second runtime.

Rust 移植は依存を管理しやすい分、互換性維持に工数がかかります。型付き JS アダプターはブラウザー機能を活用できますが実行環境が増えます。

**Trial proposal / 試行案**

Keep the package service native. Compare Rust forms and an isolated editor adapter on accessibility, transfer size and update effort before allowing exceptions.

管理サービスはネイティブのまま、Rust フォームと隔離したエディター連携で操作性、転送量、更新工数を比較して例外の可否を決めます。

Record the baseline, identical input, observed difference and reversal condition. / 基準構成、共通入力、実測差、元に戻す条件を記録します。
