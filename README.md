# warehouse-ht-scan-patterns

倉庫などの現場で使うハンディターミナル（HT）向けバーコード/QR 読み取りアプリの、**読み取り画面のパターンカタログと設計資料**。特定の製品・案件に依存しない汎用的な整理で、Vue + Capacitor 等の Web 技術ベースの HT アプリを想定しているが、考え方自体はネイティブ実装にも適用できる。

## 収録資料

### 読み取り画面の設計

| ファイル | 内容 |
|---|---|
| [scan-screen-patterns.md](scan-screen-patterns.md) | 読み取り画面のパターンカタログ。読み取りの流れ（単体／連続／紐づけ／指示主導／制御コード）、値の処理（分解・換算）、結果の扱い（項目セット／API 照会）、実装方針、確認すべき事項 |
| [scan-pattern-matrix.md](scan-pattern-matrix.md) | 状態遷移図・状態遷移表と、パターン×状態／パターン×部品のマトリクス。共通コンポーネントの仕様に落とすための整理 |

### API 連携・認証

| ファイル | 内容 |
|---|---|
| [api-piggyback-considerations.md](api-piggyback-considerations.md) | 既存 Web システムの API に相乗りする際の検討点。基盤側（認証・経路）と業務機能側の責任分界つき |
| [auth-integration-patterns.md](auth-integration-patterns.md) | 認証処理の組み込みパターン（トークン／Cookie／端末固定／モジュール委譲）と、orval の mutator への集約方針、基盤側への確認事項リスト |
| [design-considerations-business.md](design-considerations-business.md) | 業務機能側で必ず設計する事項の記入式チェックリスト（リトライと冪等性、API 対応表、排他、通信エラー UX、OpenAPI 差分運用） |

### 配布

| ファイル | 内容 |
|---|---|
| [android-closed-distribution.md](android-closed-distribution.md) | クローズド環境向け Android アプリ配布手法の比較（APK 直接／配布サーバー／MDM／ベンダーツール）と選定の目安 |

## 使い方

1. カタログでパターン（P/V/R）の語彙を揃える
2. 対象業務にパターンを割り当てる
3. マトリクスから必要な状態・部品を機械的に導出し、共通コンポーネントの仕様にする
4. 「確認すべき事項」を現場・システム側へのヒアリングリストとして使う
