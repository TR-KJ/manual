# GitHub + Pine Script Basic Skill

## 目的
Pine Script開発をGitHubで整理・管理するための基本構成メモ

---

# 基本構成

```text
MTA-PineScript/
├── README.md
├── docs/
│   ├── B1.md
│   ├── B2.md
│   ├── B3.md
│   ├── B4.md
│   ├── B5.md
│   └── changelog.md
└── src/
    ├── MTA_B1_indicator.pine
    ├── MTA_B1_strategy.pine
    ├── MTA_B5_indicator.pine
    └── MTA_B5_strategy.pine
```

---

# 各フォルダの役割

## README.md
現在の状況を書く

- 今何をやっているか
- 何が完了したか
- 次に何をやるか

---

## docs/
仕様・メモ・検証内容を書く

例：

```text
docs/B1.md
docs/B5.md
docs/changelog.md
```

---

## src/
Pine Script本体を置く

例：

```text
src/MTA_B1_indicator.pine
src/MTA_B5_strategy.pine
```

---

# GitHubブラウザ版でフォルダを作る方法

GitHubはフォルダ単体では作れない。

ファイル名欄に：

```text
docs/B2.md
```

と書く。

すると自動で：

```text
docs/
└── B2.md
```

になる。

同じく：

```text
src/MTA_B2_indicator.pine
```

と書けば：

```text
src/
└── MTA_B2_indicator.pine
```

になる。

---

# README.md の役割

README.md は「現在地」。

長くしすぎない。

例：

```md
# MTA Project

## 現在
B5検証中

## 完了
- B1
- B2

## 次
- Strategy化
```

---

# docs/B5.md に書くこと

```md
# B5

## 目的
Setup前の直近Pivot H/L取得

## 現在
インジ版で挙動確認中

## 注意点
- repaint確認
- runtime error確認

## 次
Strategy版へ移植
```

---

# Pine Script保存場所

```text
src/MTA_B5_indicator.pine
```

中にはPineコードのみを書く。

```pine
//@version=6
indicator("MTA B5")
```

---

# 命名ルール

## Pine

```text
MTA_B1_indicator.pine
MTA_B1_strategy.pine
```

## docs

```text
B1.md
B2.md
B5.md
```

---

# 開発フロー

```text
ChatGPTで作成
↓
src/へ保存
↓
docs/へ仕様保存
↓
TradingViewで検証
↓
README更新
```

---

# 重要

```text
README.md = 現在地
docs/ = 仕様・考え方
src/ = 実コード
```

この役割分担を守る。
