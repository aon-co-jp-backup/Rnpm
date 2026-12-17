# Rnpm — Codex / ChatGPT

Design only. Keep README.md and README.japan.md aligned. Record choices in DESIGN.md, evidence in PORTING.md and review gates in POLICY.md. Mark examples as hypothetical. Do not add runtime code, manifests, packages, REST routes or deployment jobs in this phase.

設計文書だけを扱います。日英 README を同期し、選択肢は DESIGN.md、検証手順は PORTING.md、審査条件は POLICY.md に記載します。例は仮定と明示し、この段階で実装、マニフェスト、パッケージ、REST 経路、配備ジョブを追加しません。

## Open choice / 未決の選択肢

Compare a single approach with a hybrid and selective reuse. Explain the added maintenance cost for solo and team projects. Keep the following trial provisional. / 単独採用、併用、長所だけを取り入れる案を比較し、個人・チーム別に保守負担を示します。以下は未決の試行案です。

Keep the package service native. Compare Rust forms and an isolated editor adapter on accessibility, transfer size and update effort before allowing exceptions.

管理サービスはネイティブのまま、Rust フォームと隔離したエディター連携で操作性、転送量、更新工数を比較して例外の可否を決めます。
