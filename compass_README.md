# Compass — Zscaler Use Case Explorer

> **課題起点で、ゼロトラストの実装力を逆引きする。**
> Reverse-lookup Zscaler capabilities from your organization's real-world challenges.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Single HTML](https://img.shields.io/badge/Format-Single%20HTML-green.svg)](#quick-start)

---

## What is Compass?

Compass は、Zscaler のケーパビリティを **ユースケース起点で逆引き** する公開ツールです。機能カタログを並べるのではなく、組織が直面する課題から「どの設計思想でそれを解けるか」を見つけ出すための地図として設計しました。

Compass is a public tool that lets you **reverse-lookup Zscaler capabilities by use case**. Instead of browsing feature catalogs, start from the challenges your organization faces and discover which architectural components are needed to solve them.

### Key Numbers

| Metric | Count |
|--------|-------|
| Use Cases | 50 |
| Platform Zones | 5 + 6 Cross-Platform |
| ZTA Components | 24 (NIST SP 800-207) |
| CISA ZTMM Pillars | 5 |
| Ecosystem Integrations | 20 |

---

## Quick Start

Compass is a **single HTML file** with zero dependencies. No build step, no server, no installation.

```bash
# Clone
git clone https://github.com/taka-taka-z/compass.git
cd compass

# Open in browser
open compass.html        # macOS
xdg-open compass.html    # Linux
start compass.html       # Windows
```

Or simply download `compass.html` and double-click it.

---

## Views

Compass provides **4 views** to explore Zscaler's platform from different angles:

### 1. Card View — ユースケース一覧

50 のユースケースをカテゴリ別に表示。各カードには課題の概要、関連ソリューション、対応する CISA ZTMM ピラーが含まれます。

### 2. ZT Matrix — ゼロトラスト・マトリクス

50 UC × 5 ZTMM ピラー（Identity / Device / Network / Application & Workload / Data）のクロス表。ゼロトラスト成熟度モデルとの対応を俯瞰できます。

### 3. ZTE Coverage — プラットフォーム充足マップ

選択したユースケース群が、Zscaler Zero Trust Exchange™ の 5 ゾーン（Secure Users / Workloads / IoT・OT / B2B / AI Security）+ 6 クロスプラットフォーム機能のどこに位置するかを可視化します。

### 4. ZTA Architecture Map — NIST SP 800-207 準拠

選択したユースケース群が、標準 ZTA の 4 レイヤーのどこまでスコープが及ぶかを表示します：

- **Control Plane**: PDP/PIP + 8 コントロールコンポーネント（EDR / SSE / DSPM / ITDR / SOC / AI SOC / AISPM / Deception）
- **Data Plane**: Subject（9 種）→ PEP（3 経路）→ Resource（4 種）

---

## Use Case Categories

| Code | Category (JA) | Category (EN) | UCs |
|------|---------------|---------------|-----|
| SA | セキュアアクセス | Secure Access | 8 |
| TP | 脅威防御 | Threat Protection | 8 |
| DP | データ保護 | Data Protection | 3 |
| CS | クラウド/SaaS制御 | Cloud/SaaS Control | 3 |
| DX | デジタルエクスペリエンス | Digital Experience | 3 |
| AI | AIセキュリティ | AI Security | 4 |
| OT | OT/IoTセキュリティ | OT/IoT Security | 3 |
| SC | サプライチェーン対策 | Supply Chain | 3 |
| IR | インフラレジリエンス | Infrastructure Resilience | 2 |
| AP | 資産管理・態勢管理 | Asset & Posture Management | 4 |
| CG | コンプライアンス | Compliance & Governance | 4 |
| GR | グローバル/地域要件 | Global & Regional | 3 |
| NW | ネットワーク/IP要件 | Network/IP Requirements | 2 |

---

## Selection & Coverage Workflow

1. **Select** — カードビューで関心のあるユースケースの `+` ボタンをクリック
2. **Review** — 画面下部のフローティングバーで選択数・関連機能数・充足率を確認
3. **Visualize** — 「ZTE カバレッジ」ビューでプラットフォーム上のカバー範囲を確認
4. **Architect** — 「ZTA マップ」ビューで NIST SP 800-207 準拠のアーキテクチャスコープを確認

---

## Technology

- **Format**: Single HTML file（HTML + CSS + JavaScript、外部依存なし）
- **Size**: ~96 KB
- **Browser**: Chrome / Edge / Firefox / Safari（モダンブラウザ）
- **Offline**: 完全オフライン動作（ネットワーク接続不要）
- **Responsive**: デスクトップ / タブレット / モバイル対応

---

## Data Sources & References

| Source | Usage |
|--------|-------|
| [NIST SP 800-207](https://csrc.nist.gov/publications/detail/sp/800-207/final) | ZTA Architecture Map の構造定義 |
| [CISA Zero Trust Maturity Model v2](https://www.cisa.gov/zero-trust-maturity-model) | ZT マトリクスの 5 ピラー定義 |
| Zscaler Public Documentation | ソリューション名・プラットフォーム構造 |

---

## Documentation

- **[操作ガイド（日本語）](docs/guide_ja.md)** — 画面構成・操作手順・活用シナリオ
- **[CHANGELOG](CHANGELOG.md)** — バージョン履歴

---

## Disclaimer

Compass は Zscaler の公式ツールではありません。個人プロジェクトとして、ゼロトラストアーキテクチャの理解促進を目的に作成・公開しています。

- 掲載されているソリューション名・機能名は公開情報に基づきます
- 価格・ライセンス・SKU 等の商業情報は一切含まれていません
- UC と ZTA コンポーネントのマッピングは著者の実務経験に基づく推論であり、Zscaler 社の公式見解ではありません

Compass is not an official Zscaler tool. It is a personal project aimed at promoting understanding of zero trust architecture. All solution and feature names are based on publicly available information. No pricing, licensing, or SKU data is included.

---

## License

[MIT License](LICENSE)

---

## Author

**Taka Omine** — Evangelist & Transformation Architect, Zscaler Japan

- LinkedIn: [Profile](https://www.linkedin.com/in/taka-omine/)
- GitHub: [taka-taka-z](https://github.com/taka-taka-z)

---

## Related Projects

- [ai-trialogue](https://github.com/taka-taka-z/ai-trialogue) — AI 三者会談ツール（Claude + ChatGPT + Gemini）
