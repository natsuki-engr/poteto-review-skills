# poteto-review-skills

Lauren Tan（@poteto）の思想に基づいたコードレビューエージェントを、各プロジェクト・言語に合わせて生成するためのメタスキル集です。

## 使い方
1. このリポジトリをcloneする
2. 対象プロジェクトでエージェントに `skills/generate-project-review-skill/SKILL.md` を読ませる
3. 生成されたプロジェクト固有のレビューSkillを配置する

## 構成
- `core/principles.md`: 言語非依存のコア原則
- `skills/generate-project-review-skill/`: プロジェクト向けSkillを生成するメタSkill
