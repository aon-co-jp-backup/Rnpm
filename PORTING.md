# Port review / 移植手順案

1. Pin the source and verify redistribution terms. Inventory exports, DOM use, native modules and install scripts without executing them. / 原典を固定し再配布条件を確認します。公開機能、DOM、ネイティブ依存、インストールスクリプトは実行せずに調査します。
2. Capture observable behavior in isolated fixtures. For a modal, cover keyboard opening, Escape, focus return and repeated mounting. / 隔離した例で挙動を記録します。モーダルではキー操作、Escape、フォーカス復帰、再配置を試します。
3. Let AI propose a minimal diff and missing tests. Compare output, errors and resource use with the pinned upstream. Record unsupported behavior explicitly. / AI に差分と不足テストを提案させ、原典と出力、エラー、資源使用量を比較します。未対応の挙動を明記します。
4. Review the lockfile and downstream builds. On regression restore the prior approved snapshot and repeat the fixtures. / ロックファイルと利用側ビルドを確認し、退行時は直前の承認済みスナップショットに戻して再検証します。
