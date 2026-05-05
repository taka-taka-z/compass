# Changelog

All notable changes to Compass are documented in this file.

## [0.11] - 2026-05-04

### Changed
- **ZTA Architecture Map**: DATA PLANE コンテナを強化（背景色・ボーダーを明確化し PEP がデータプレーン内に位置することを視覚的に表現）
- **PEP カラム**: 独立したボックス化（primary 系グラデーション背景 + 1.5px ボーダー）でポリシー施行ポイントとしての役割を強調
- **プレーンラベル**: CONTROL PLANE / DATA PLANE のラベルを同等の視覚ウェイトに強化
- **フロー矢印**: Subject → PEP → Resource の矢印を拡大・着色（primary 色）

## [0.10] - 2026-05-04

### Added
- **ZTA Architecture Map ビュー**: NIST SP 800-207 準拠の ZTA 構造図を追加（4 つ目のビュー）
- **ZTA データ構造**: Subject（9 種）/ PEP（3 種）/ Resource（4 種）/ Control（8 種）= 24 コンポーネント
- **UC_ZTA マッピング**: 50 UC 全件に対する ZTA コンポーネント割り当て
- コントロールプレーン（ダーク背景）とデータプレーン（ライト背景）の二層レイアウト

### Changed
- 既存「カバレッジ」ビューを「ZTE カバレッジ」にリネーム

## [0.9] - 2026-05-04

### Changed
- **選択ボタンを最左端に移動**: リスト UI の標準位置に合わせ、視認性・操作性を向上
- **余白拡大**: 縦横の padding / gap を増やし、行間の呼吸感を確保
- **タイトルサイズ拡大**: fs-md → fs-lg に変更
- **sa8 タイトル変更**: 「モバイル/フィールドユーザーのZT接続」→「IoTデバイスのゼロトラスト接続」
- **voice::before の // 干渉を削除**

## [0.8] - 2026-05-04

### Changed
- **UC カードを「行ベースのリスト」に転換**: グリッド → flex column。カードの概念を廃止
- **装飾 box-shadow を全廃**: ホバー・選択時のシャドウによる「幻の枠」を除去
- **border-left 縦線を削除**: voice の border-left:2px を除去
- **レイアウト**: 4 カラム grid（選択ボタン / カテゴリ / メイン / メタ）
- **レスポンシブ**: 900px / 600px ブレークポイントで段階的にカラム縮退

## [0.7] - 2026-05-04

### Fixed
- **タイトル消失問題**: 未定義 CSS 変数（--font-display, --cyan, --cyan-glow 等）を定義
- **i18n 上書き問題**: heroTitleHTML を「インフラの常識を、真のゼロトラストで塗り替える。」に統一
- **PIN/PINNED 表記**: コンパクトな `+` / `✓` のみに簡素化

## [0.6] - 2026-05-04

### Changed
- **ヒーローをマニフェスト級に再設計**: 大型ディスプレイ見出し、radial gradient 背景、ドットパターン、脈動ドット eyebrow
- **UC カードにエンゲージメント設計**: ホバー時 translateY + カテゴリ色シャドウ、選択時二重ボーダー
- **ZTE Map の充足率をヒーロー級表示**: 3rem の巨大 % + ラベル
- **FAB バーに backdrop-filter blur 追加**
- **ヒーローコピー変更**: 「課題から、ゼロトラスト設計へ。」

### Fixed
- **Cross-Platform**: MCP Gateway を「AI Security & Governance」に統合・改名（9 IDs）

## [0.5] - 2026-05-04

### Changed
- **Anti-AI スロップ規則適用**: 角丸縮小（12px→4-6px）、ピル型全廃、装飾 box-shadow 全廃、hover translateY 削除
- **border-top → border-left**: UC カード・ドロワーの色バーを左に
- **トップバー**: backdrop-filter blur → フラット白背景
- **フッター**: ネイビー背景 → 白背景 + トップボーダー

## [0.4] - 2026-05-04

### Changed
- **ZTE Coverage Map を Amp 風に再設計**: 5 ゾーン横並び、塗りベース slot、カウントバッジ、Cross-Platform バッジ、凡例
- **Zero Trust Firewall を Cyber Threat Protection に統合**: 独立カテゴリ廃止（13 IDs に拡充）

## [0.3] - 2026-05-04

### Removed
- **Ztelier 表記**: タイトル・ヘッダー・フッター・メタ表記から全て削除
- **JA/EN 切替**: 言語切替ボタン削除、日本語固定

### Added
- **UC 選択機能**: カード右上の `+` ボタンでトグル
- **フローティングバー（FAB）**: 選択 UC 数・関連機能数・プラットフォーム充足率を表示
- **カバレッジビュー**: 選択 UC に基づく ZTE Coverage Map
- **ARCH データ統合**: Zscaler プラットフォーム構造（5 zones + cross）

## [0.2] - 2026-05-04

### Changed
- **Amp v2.0.4 データ統合**: 13 カテゴリ × 49 UC に拡張
- **tp8 追加**: 「Deception による能動的防御」（50 UC に）
- **ZT ピラーマトリクス**: ZTMM_MAP 統合
- **エコシステム連携**: 20 種統合

## [0.1] - 2026-05-04

### Added
- **初版リリース**: 24 UC × 8 カテゴリのキュレーション版
- カードビュー / ZT マトリクスビュー
- 検索 / カテゴリフィルタ
- UC 詳細ドロワー
- レスポンシブ対応
