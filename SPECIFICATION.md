# ECAPI Specification

**Version 0.1 (Draft)**

---

## 1. Purpose（目的）

ECAPI（Event-based Common Accounting API）は、取引に関する「事実」を、特定の会計ソフトやUIに依存しない共通イベントフォーマットとして表現・交換するための仕様である。

本仕様は、

- 請求書
- 領収書
- 経費精算
- 会計入力

といった会計事務の前段に位置する「**取引事実の流通**」を目的とする。

---

## 2. Non-Goals（本仕様が扱わないこと）

ECAPIは以下を目的としない。

- 会計判断（勘定科目・仕訳）
- 税務判断
- UI / 帳票の定義
- 長期保存の保証
- 法的証明の最終責任

これらはECAPIを利用する各システムの責務とする。

---

## 3. Design Principles（設計原則）

### 3.1 Event-based

取引は「状態」ではなく**発生した出来事（イベント）**として表現する。

### 3.2 Append-only

イベントは不変であり、修正や上書きは行わない。

### 3.3 Separation of Fact and Interpretation

事実（いつ・誰と・いくら）と解釈（経費・私費・会計処理）を分離する。

### 3.4 Minimal and Neutral

業界・国・ベンダー固有の概念を持ち込まない。

---

## 4. Core Concepts（基本概念）

### 4.1 Event

取引に関する最小単位の事実。

### 4.2 Party

取引に関与する主体（個人・法人）。

### 4.3 Event ID

イベントを一意に識別するID。

### 4.4 Event Hash

イベント内容から生成されるハッシュ値。

---

## 5. Event Lifecycle（イベントのライフサイクル）

```
1. 取引が発生する
       ↓
2. ECAPIイベントとして生成される
       ↓
3. 一意なIDとタイムスタンプが付与される
       ↓
4. 下流システムに取り込まれる
       ↓
5. ECAPI側では一定期間後に削除される（TTL）
```

> ECAPIは通過点であり、保管庫ではない。

---

## 6. Event Schema（基本スキーマ）

```json
{
  "event_id": "ecapi-2026-000001",
  "event_type": "purchase",
  "occurred_at": "2026-02-10T12:30:00+09:00",
  "received_at": "2026-02-10T12:30:05+09:00",
  "issuer_ref": "person:abc123",
  "counterparty_ref": "company:def456",
  "amount_total": 11000,
  "currency": "JPY",
  "event_hash": "sha256:...",
  "confidence": "provider_exported",
  "detail_ref": {
    "type": "external",
    "uri": "https://example.com/details/abc",
    "hash": "sha256:..."
  }
}
```

### フィールド説明

| フィールド | 型 | 説明 |
|-----------|------|------|
| `event_id` | string | イベントを一意に識別するID |
| `event_type` | string | イベントの種類（purchase, sale, refund など） |
| `occurred_at` | ISO 8601 | 取引が発生した日時 |
| `received_at` | ISO 8601 | ECAPIがイベントを受信した日時 |
| `issuer_ref` | string | イベントを発行した主体への参照 |
| `counterparty_ref` | string | 取引相手への参照 |
| `amount_total` | number | 取引総額（最小通貨単位） |
| `currency` | string | 通貨コード（ISO 4217） |
| `event_hash` | string | イベント内容のハッシュ値 |
| `confidence` | string | 信頼度レベル |
| `detail_ref` | object | 明細への参照（オプション） |

---

## 7. Confidence Levels（信頼度）

イベントの取得方法に応じて信頼度を明示する。

| Level | Meaning |
|-------|---------|
| `system_confirmed` | 直接連携・公式生成 |
| `provider_exported` | CSV / 電子レシート |
| `self_declared` | OCR / 手入力 |

---

## 8. Detail Reference（明細参照）

ECAPIは明細データを保持しない。明細は外部リソースとして参照される。

- URI
- ハッシュ

により、内容の同一性を検証可能とする。

```json
{
  "detail_ref": {
    "type": "external",
    "uri": "https://example.com/details/abc",
    "hash": "sha256:a1b2c3d4e5f6..."
  }
}
```

---

## 9. Endorsement / Forwarding（裏書・転送）

取引イベントは、個人から法人など別主体へ**裏書（endorsement）**として転送されることがある。

裏書は**新しいイベントとして記録**される。

```json
{
  "event_id": "ecapi-2026-000002",
  "event_type": "endorsement",
  "occurred_at": "2026-02-11T09:00:00+09:00",
  "original_event_ref": "ecapi-2026-000001",
  "from_ref": "person:abc123",
  "to_ref": "company:xyz789"
}
```

---

## 10. Time and Timestamping

初期フェーズでは、ECAPI内部のタイムスタンプとハッシュ連鎖により順序性と改ざん耐性を確保する。

第三者タイムスタンプ（TSA）は**オプション**とする。

---

## 11. Data Retention（保存期間）

ECAPIはイベントを無期限に保存しない。

- デフォルトTTL：**14日**（例）
- 下流システムは期間内に取り込む責任を持つ

---

## 12. Security Considerations

- 個人番号・法人番号を直接保持しない
- 派生ID（hash-based reference）を使用する
- イベントは改ざん検知可能な形式で扱う

---

## 13. Versioning Policy

- [Semantic Versioning](https://semver.org/) に準拠
- 破壊的変更はメジャーバージョンアップ時のみ

---

## 14. License

This specification is licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**.

https://creativecommons.org/licenses/by/4.0/

---

## 15. Governance

本仕様はオープンに公開される。

- フォークは自由
- メイン仕様へのマージはメンテナの判断による

---

## 16. Philosophy

> **ECAPI is not an accounting system.**
> **It is a common language for accounting facts.**

---

## Appendix A: Event Types（イベント種別）

| Type | Description |
|------|-------------|
| `purchase` | 購入 |
| `sale` | 販売 |
| `refund` | 返金 |
| `endorsement` | 裏書・転送 |

---

## Appendix B: Party Reference Format（主体参照形式）

```
person:{hash}     - 個人
company:{hash}    - 法人
```

---

## Changelog

### v0.1 (Draft)
- 初期仕様の策定
