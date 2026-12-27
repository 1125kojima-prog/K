# K

Claude Code用のスキル集。スキルは `.claude/skills/<スキル名>/SKILL.md` に置く。

## clean-slide-design

AIに資料・スライドを作らせる時のデザインスキル。「脱パワポっぽさ」の引き算デザイン7ルール。

1. 見出しの上に小さな英語の飾りを付けない
2. 背景は白、文字は黒か濃いグレー
3. グラデーション禁止。図形もグラフも単色
4. 使う色は1色だけ。グラフは見てほしい要素だけ色付けし、他はグレー
5. 項目に飾りの番号を付けない（順番に意味がある手順のときだけ）
6. 内容を枠で囲わない。細い線と余白で区切り、左端をそろえる
7. 一番伝えたい数字は他の2倍の大きさにする。1スライドに主役は1つ

詳細は [SKILL.md](.claude/skills/clean-slide-design/SKILL.md) を参照。元ネタ: Instagram @kireina_shiryo の資料デザイン改善リール。

### 使い方

- このリポジトリでClaude Codeを開くと自動で読み込まれる。スライドや資料の作成を頼むと適用され、`/clean-slide-design` で明示的に呼び出すこともできる。
- 他のプロジェクトでも使う場合は、`.claude/skills/clean-slide-design` を `~/.claude/skills/` にコピーする。
