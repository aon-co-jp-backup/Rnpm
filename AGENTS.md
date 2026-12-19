# Rnpm — Codex / ChatGPT

Design only. Keep README.md and README.japan.md aligned. Record choices in DESIGN.md, evidence in PORTING.md and review gates in POLICY.md. Mark examples as hypothetical. Do not add runtime code, manifests, packages, REST routes or deployment jobs in this phase.

設計文書だけを扱います。日英 README を同期し、選択肢は DESIGN.md、検証手順は PORTING.md、審査条件は POLICY.md に記載します。例は仮定と明示し、この段階で実装、マニフェスト、パッケージ、REST 経路、配備ジョブを追加しません。

## Open choice / 未決の選択肢

Compare a single approach with a hybrid and selective reuse. Explain the added maintenance cost for solo and team projects. Keep the following trial provisional. / 単独採用、併用、長所だけを取り入れる案を比較し、個人・チーム別に保守負担を示します。以下は未決の試行案です。

Keep the package service native. Compare Rust forms and an isolated editor adapter on accessibility, transfer size and update effort before allowing exceptions.

管理サービスはネイティブのまま、Rust フォームと隔離したエディター連携で操作性、転送量、更新工数を比較して例外の可否を決めます。

## Automatic updates / 自動更新

After acceptance, serve Rnpm through open-easy-web at https://easy-web.tokyo/rnpm. This is a design proposal. Check opted-in dependencies daily and automatically apply approved patches after aruaru-llm review and reproducible tests. Rnpm upgrades and package publication require separate approval.

完成後は open-easy-web の https://easy-web.tokyo/rnpm で運用します。現在は設計段階です。利用者が有効にした依存だけを毎日確認し、aruaru-llm の審査と再現試験を通った承認済みパッチを自動適用する予定です。本体の更新とパッケージ公開は別の承認対象です。

Resume with the simulated review in pl2pl examples/ai-bridge/test_update.py. No production route, scheduled job or package installation has been enabled. / 再開時は pl2pl の判定試験から確認します。本番経路、定期実行、パッケージ導入は未設定です。
