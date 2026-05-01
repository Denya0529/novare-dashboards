# NOVARE Realtime AI Dashboards

清水建設 NOVARE 建物 AI システムの 2026 年 4 月分品質・コスト可視化ダッシュボード。

## Live URLs

GitHub Pages 経由で公開：

- **入口（ナビ）**: <https://denya0529.github.io/novare-dashboards/>
- **品質ダッシュボード**: <https://denya0529.github.io/novare-dashboards/quality-dashboard.html>
- **コストダッシュボード**: <https://denya0529.github.io/novare-dashboards/cost-dashboard.html>

## 構成

| ファイル | 内容 |
|---|---|
| `index.html` | 2 つのダッシュボードへのナビゲーション |
| `quality-dashboard.html` | 5 軸品質分析（4/23 客户フィードバック対応版） |
| `cost-dashboard.html` | 日次コスト推移 + 異常日フィルタ |

## データソース

- GBase メッセージ履歴 CSV（`質問時間 / 質問 / 回答 / フィードバック / タイプ / タグ`）
- Realtime 通話ログ（Voice Engine + Reasoning Engine 双トークン課金）

## データカットオフ

**2026-04-22** 時点のスナップショット。月次更新時は本番データから再生成して上書き。

## 依存（CDN）

- Tailwind CSS（CDN 版）
- ECharts 5.5.0
- Google Fonts: Inter / Noto Sans JP / JetBrains Mono

オフライン環境では描画されません。社内クローズド網で見る場合は CDN を inline 化した別版が必要。

## 運用メモ

- 静的 HTML 単体構成。サーバ不要。
- スタイル基準は cost-dashboard 側。quality 側は同じ CSS 変数（`--c1`〜`--c7`、`--ink`、`--ink-soft`）を流用。
- 4/23 NOVARE 定例で客户（及川さん DX エバンジェリスト）から「単一の 92.5% 数字ではなく対外発表に耐える指標構成を」との要望を受けて quality 側を新設。
