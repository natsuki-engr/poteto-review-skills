---
name: generate-project-review-skill
description: Generate a project-specific poteto-style review skill based on core principles and the target repository's language and setup.
---

# Generate Project Review Skill

このSkillは、対象プロジェクト向けのpoteto-styleレビューSkillを生成します。

## 手順

1. `../../core/principles.md` を読み込む
2. 対象リポジトリの言語、フレームワーク、既存のlint/型/テスト設定を調査する
3. コア原則をそのプロジェクトに合わせて具体化したレビューSkill（SKILL.md）を生成する
4. 生成したSkillを出力する

## 生成するSkillの要件

- コア原則を維持する
- 言語・ツール固有の具体例を追加する（例: TypeScriptならESLint, useEffect禁止など）
- 出力形式はコア原則に従う
