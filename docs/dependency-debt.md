# dependency-debt

上げられない依存関係の台帳。「未マージPR数」ではなくこの表を棚卸し・監査の対象にする。
`/dependabot-maintenance` スキルがこのファイルを参照・更新する（スキーマ変更禁止）。

| Package | Current | Target | Blocker | Type | Revisit condition | Recorded |
| ------- | ------- | ------ | ------- | ---- | ----------------- | -------- |
| @types/node | 22.20.5 | 26 | package.json の engines が node >=22.18 のため、型定義も 22 系に揃える（方針による見送り。dependabot.yml で major を ignore） | infra | engines の node 下限を 26 系へ上げたとき | 2026-12-19 |

<!--
運用メモ:
- Type: temporary（上流未対応など一時的ブロック。PRは寝かせる） / infra（インフラ・環境都合。PRはClose + dependabot.ymlにignore追加） / behavior-change（挙動変更を伴い検証が必要）
- Revisit condition: 「上流のissue #NNN が閉じたら」「PHP 8.5 移行後」など、再挑戦の条件を具体的に書く
- 解消したら行を削除する（履歴は git log が持つ）
-->
