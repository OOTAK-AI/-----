# フランジ検索ツール 統合・最適化プラン

## Context
index.html と index01.html が同じフランジ検索ツールの重複コピーになっている。良い方を残して統合し、ファイル名を分かりやすく変更、コードを最適化する。

## Step 1: ファイル選定 - index.html を採用、index01.html を削除

**index.html を選ぶ理由:**
- SEOメタタグ（description, keywords, robots）が設定済み
- AdSense pub IDが有効値（`ca-pub-2961402418123533`）
- 不要な `padding-bottom: 120px` がなくクリーン
- 591行 vs 612行で簡潔

**index01.html の問題点:**
- SEOメタタグなし
- AdSense IDがダミー値（`ca-pub-xxxxxxxxxxxxxxxx`）で本番利用不可
- 広告レイアウト実験コードが残存

## Step 2: ファイル名変更

`index.html` → `flange-bolt-finder.html`

- 英語ファイル名でURLエンコーディング問題を回避
- フランジ特定 + ボルト推奨の両機能を端的に表現
- ハイフン区切りはSEO・命名規則として標準的

## Step 3: コード最適化（5項目）

### 3-1. デッドコード除去
- コメントアウトされた `.ad-container` CSS（229-244行目）を削除
- コメントアウトされた AdSense HTML（329-342行目）を削除
- 不要コメント `<!-- AdSense準備用 -->` を削除
- AdSenseスクリプト本体（有効ID付き）は将来用に残す

### 3-2. CSS変数の導入
頻出する色値を `:root` で変数化:
```css
:root {
    --color-primary: #4299e1;
    --color-primary-dark: #3182ce;
    --color-text: #4a5568;
    --color-text-dark: #2d3748;
    --color-border: #e2e8f0;
    --color-success: #48bb78;
    --color-success-dark: #38a169;
}
```

### 3-3. マジックナンバーの定数化
```javascript
const CONFIG = {
    ACCURACY_THRESHOLD: 60,
    MAX_RESULTS: 4,
    THREAD_PROTRUSION_TURNS: 2.5,
    ROUNDING_UNIT: 5,
    GASKET_THICKNESS: { RF: 3, FF: 2 },
    WEIGHT: { DIAMETER: 40, BOLT_HOLES: 30, THICKNESS: 20, PCD: 10 }
};
```

### 3-4. 入力バリデーション強化
- `parseInt` に基数 `10` を明示
- `isNaN` による明確なNaN判定
- 正の数チェック追加
- PCD入力時のバリデーション追加

### 3-5. inline onclick → addEventListener
ボタンにIDを追加し、`addEventListener` でイベント登録に変更。

## 実施しない最適化
- **innerHTML → DOM API:** 可読性が高く、XSSリスクなし（表示は数値のみ）。書き換えると冗長化する
- **データベースの外部JSON化:** 単一HTMLの完結性を失う。オフライン利用に不向き
- **ビルドツール導入:** 単一ファイルツールに対して過剰

## 対象ファイル
- `index.html` → 編集・リネーム対象
- `index01.html` → 削除対象

## 検証方法
1. `flange-bolt-finder.html` をブラウザで開く
2. 測定値を入力（例: 外径220, 穴数8, 厚み24）して検索実行
3. 結果が正しく表示されること（JIS 5K/10K/20K 100A が上位に出る）
4. 「新しい測定を開始」ボタンで入力画面に戻ること
5. 空欄・不正値での入力時にエラーメッセージが出ること
