# AI Influencer Clicker

AIインフルエンサーを育成する、ブラウザで遊べるSNSシミュレーションゲームです。  
`index.html` を開くだけでプレイできます。

## ファイル構成

- `index.html` : ゲーム本体（UI + クライアントロジック）
- `game-logic-spec.md` : 裏側ロジックの仕様書

## 遊び方

1. **Post & Boost** ボタンを押してフォロワーを増やす
2. フォロワーを消費してアップグレードを購入
   - Post Power
   - Auto Poster
   - Viral Chance
3. バズ発生で大きく成長、炎上で一時的に減少
4. 自動投稿で放置成長

## ローカルでの起動方法

### かんたん起動（推奨）

```bash
cd /workspace/-
python3 -m http.server 4173
```

ブラウザで以下を開く：

- `http://localhost:4173/index.html`

## セーブ仕様

- `localStorage` に自動保存
- 5秒ごとにオートセーブ
- ページ離脱時にも保存

## 補足

- デザインはTailwind CDNを利用
- ゲームバランスは `game-logic-spec.md` を基準に調整可能
