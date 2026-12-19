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

## Automatic updates / 自動更新

Hypothetical fixture: 1.2.3 → 1.2.4 may qualify. Hold 1.3.0, 2.0.0, prereleases, digest mismatches, concurrent edits and failed AI review. Simulate service failure after switching, restart during recovery and a repeated scan. Verify that the old snapshot is usable and the same failing digest is never retried automatically. / 仮想例ではパッチだけを候補とし、マイナー、メジャー、試験版、ハッシュ不一致、同時編集、AI審査失敗は保留します。切替後の障害、復旧中の再起動、再走査を試験し、旧版の動作と失敗した版の再適用防止を確認します。

After staging, verify https://easy-web.tokyo/rnpm, direct reloads, deep links, asset paths, mobile and desktop access, authorization and isolation from adjacent routes. Restore the previous open-easy-web routing snapshot if any check fails. / ステージングで上記URL、再読込、深いリンク、資産、スマホとPC、認可、他経路への影響を検証します。失敗時は open-easy-web の直前の経路設定に戻します。
