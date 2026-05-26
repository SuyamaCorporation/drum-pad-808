# 8パッド・ドラムマシン

- **スラグ**: drum-pad-808
- **カテゴリ**: F:audio
- **配分バケット**: 遊び (cycle3 2/3)
- **スコア**: F=8 N=7 V=8 FUN=10 R=1 / 総合=9.7

## 機能要旨

KICK / SNARE / HH-C / HH-O / CLAP / TOM / RIM / COW の 8 パッドを Web Audio API で 808 風純合成。タップ or キーボード（1-8）で叩ける。16 ステップシーケンサで打ち込み可能（BPM 40-240）。プリセット 4 種（House/Rock/HipHop/Break）+ ランダム生成 + 状態 localStorage 永続。

## 使い方

1. 上部の 8 パッドをタップ or キー [1]〜[8] で叩く
2. 「▶ 再生」で 16 ステップシーケンス開始
3. 各セル（cellグリッド）クリックで打ち込み ON/OFF
4. BPM 入力で速度調節
5. プリセットボタンで人気パターン即投入
6. 🎲 ボタンでランダム生成

## localStorage キー一覧

- `drum-pad-808:seq` — 16 ステップ × 8 パッドのシーケンス状態

## ビジュアル要件 (v1.2)

- ダークストーングラデ背景
- 8パッドは各色グラデ + `hit` 弾みアニメ（0.18秒）+ glow
- 再生中のステップ LED と現在ステップ outline
- ON セルは琥珀 + glow shadow
- ステップセルホバー時の `scale(1.08)`

## アクセシビリティ最低限 (v1.2)

- 全パッドは `role="button" tabindex="0" aria-label`（キー番号も含む）
- 全ステップセルに `aria-label`（パッド名+ステップ番号）
- 再生/停止/プリセット/BPM 全てに `aria-label`
- Space/Enter でパッド・セル操作
- キーボード 1〜8 でショートカット入力

## 外部依存

- Tailwind CDN のみ
- システムフォントスタック
- Web Audio API（標準・全 8 種は純合成・サンプル音源なし＝著作権ゼロ）

## 起動方法

`index.html` をブラウザで開く。

## 注意

- iOS Safari は最初のタップで AudioContext 起動が必要（パッドタップで自動 resume）
- 808 は数値で商標非該当（Roland TR-808 商品名は使わず "8パッド ドラムマシン" 表記）
