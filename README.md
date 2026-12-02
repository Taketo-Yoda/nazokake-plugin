# nazokake-plugin

コードの話題を日本の伝統的な言葉遊び「なぞかけ」にする Claude Code プラグイン。

開発中の息抜きに、現在の作業内容（ファイル名、言語、フレームワーク、エラーメッセージなど）をお題にして、なぞかけを自動生成します。技術用語と日常語の同音異義語（掛詞）を使った言葉遊びを楽しめます。

## なぞかけとは

日本の伝統的な言葉遊びです。「○○とかけまして△△ととく、その心は……どちらも□□でしょう」という形式で、2つの異なる話題を同音異義語（掛詞）で結びつけます。技術的な話題を自然言語のダジャレに変換する、ちょっとした遊び心のあるスキルです。

## インストール

```bash
# マーケットプレースを追加
claude plugin marketplace add Taketo-Yoda/nazokake-plugin

# プラグインをインストール
claude plugin install nazokake@nazokake-marketplace
```

または Claude Code セッション内で:

```
/plugin marketplace add Taketo-Yoda/nazokake-plugin
/plugin install nazokake@nazokake-marketplace
```

## 使い方

Claude Code セッション内で `/nazokake:nazokake` を実行すると、現在の作業内容をお題になぞかけを生成します。

## 出力例

```
🎭 お題: React

「React」とかけまして「失恋した人」ととく。
その心は……
どちらも「レンダリング（恋だりんぐ）」が止まらないでしょう。
```

## What is Nazokake?

Nazokake is a traditional Japanese wordplay format: "X is like Y — because they both involve Z," where Z is a pun (homophone or near-homophone) that connects two unrelated topics. This plugin generates nazokake using your current coding context as the topic, blending technical jargon with everyday Japanese in a humorous way.

## ライセンス

MIT
