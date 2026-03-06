# AIインフルエンサー・クリッカー ゲームロジック企画書

## 1. 目的

プレイヤーは AI インフルエンサーを成長させ、投稿・アップグレード・自動投稿・バズを活用してフォロワー数を伸ばす。
本企画書は **UI/演出を除外し、裏側ロジックのみ** を定義する。

---

## 2. コア要素

| 要素 | 内容 |
|---|---|
| フォロワー | 主スコア / 通貨 |
| 投稿ボタン | 手動クリックでフォロワー増加 |
| ランダムコメント | 投稿時の反応イベント（演出トリガー） |
| バズ | 低確率でフォロワー爆増 |
| オート投稿 | 時間経過で自動増加 |
| アップグレード | 投稿効率やバズ率などを強化 |

---

## 3. 状態変数

ゲーム内状態は以下を保持する。

| 変数 | 意味 | 初期値例 |
|---|---|---|
| `followers` | 現在フォロワー数 | `0` |
| `totalPosts` | 総投稿数 | `0` |
| `likes` | 累計いいね数 | `0` |
| `level` | インフルエンサーレベル | `0` |
| `engagementRate` | エンゲージメント率 | `0.1` |
| `autoPosters` | 自動投稿ユニット数 | `0` |
| `postPower` | 手動投稿の倍率 | `1.0` |
| `viralChance` | バズ発生確率 | `0.01` |
| `autoPower` | 自動投稿1ユニットあたりの秒間増加 | `1` |
| `scandalChance` | 炎上確率（任意） | `0.0` |

---

## 4. 投稿ロジック（手動）

投稿ボタン押下時に実行。

- `baseGain`：`1〜10` の乱数
- `randomFactor`：`0.8〜1.5` の乱数
- `gain = baseGain × postPower × randomFactor`

更新処理：

1. `followers += gain`
2. `likes += gain × engagementRate`
3. `totalPosts += 1`
4. バズ判定（後述）
5. 炎上判定（任意）
6. レベル再計算
7. エンゲージメント率再計算

---

## 5. バズシステム

投稿ごとに確率判定を行う。

```text
if random(0,1) < viralChance:
    followers += followers × viralMultiplier
```

- `viralMultiplier` は `5〜20` の範囲で抽選
- 発生時は単発のスパイク成長を与える

---

## 6. 炎上イベント（オプション）

投稿ごとに低確率で減少イベント。

```text
if random(0,1) < scandalChance:
    followers -= followers × penalty
```

- `penalty` 例：`0.05`（5%減）
- 下限：`followers = max(followers, 0)`

---

## 7. 自動投稿システム

1秒ごとのゲームループで実行。

```text
autoFollowers = autoPosters × autoPower
followers += autoFollowers
```

- 実行周期：`1000ms`
- 自動投稿分も `likes` 加算対象にしてよい（設計選択）

---

## 8. レベルシステム

フォロワー数を対数で圧縮してレベル算出。

```text
level = floor(log10(followers))
```

| フォロワー | レベル |
|---:|---:|
| 10 | 1 |
| 100 | 2 |
| 1,000 | 3 |
| 10,000 | 4 |

※ `followers <= 0` の場合は `level = 0` とする。

---

## 9. エンゲージメント率

フォロワー増加に伴って低下する関数。

```text
engagementRate = 0.1 × (1 / log10(followers + 10))
```

- 巨大アカウント化による反応率低下を再現
- 最小値を設ける場合は `max(minRate, engagementRate)` を採用

---

## 10. アップグレードシステム

フォロワーを消費して永続強化。

### 10.1 投稿強化

- `cost = 100 × (postPowerLevel + 1)`
- 効果：`postPower += 0.5`

### 10.2 オート投稿強化

- `cost = 500 × (autoPosters + 1)`
- 効果：`autoPosters += 1`

### 10.3 バズ率アップ

- `cost = 1000 × (viralUpgradeLevel + 1)`
- 効果：`viralChance += 0.01`（上限推奨：`0.5`）

---

## 11. 成長カーブ

進行の基本サイクル：

1. 手動投稿で初速を作る
2. フォロワーを投資して効率化
3. 自動投稿で放置成長を確立
4. バズで大きなジャンプを狙う
5. 再投資で指数成長に入る

数式モデル（概念）：

```text
growth = manual + auto + viral
manual = clicks × postPower
auto   = autoPosters × time
viral  = random spike
```

---

## 12. 保存データ

保存対象：

- `followers`
- `totalPosts`
- `likes`
- `autoPosters`
- `postPower`
- `viralChance`
- `level`

保存先：`localStorage`

保存タイミング案：

- 5秒ごとの自動保存
- アップグレード購入時
- ページ離脱時

---

## 13. ゲームループ仕様

1秒ループ（Tick）で最低限実行する処理。

1. 自動投稿増加
2. いいね加算（採用時）
3. レベル再計算
4. エンゲージメント率再計算
5. オートセーブ判定

---

## 14. 報酬設計（内部ロジック観点）

| トリガー | 報酬タイプ |
|---|---|
| クリック | 即時増加（短周期報酬） |
| ランダムコメント | 社会的反応（演出フック） |
| バズ | 大当たり（変動報酬） |
| レベルアップ | 到達報酬 |
| オート投稿 | 長周期報酬（放置価値） |

---

## 15. 想定プレイ時間

| フェーズ | 目安 |
|---|---|
| 初期立ち上がり | 5分 |
| 成長実感フェーズ | 30分 |
| 放置育成フェーズ | 数時間 |

