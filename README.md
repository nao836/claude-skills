# claude-skills

Claude Code 用の自作スキル集（`~/.claude/skills`）。

| スキル | 内容 |
|---|---|
| [commit-msg](commit-msg/SKILL.md) | コミットするときに、ステージ済みの差分からコミットメッセージを作る（接頭辞・件名・本文のルール付き） |
| [show-me](show-me/SKILL.md) | 直前の説明をツリー・表・図などのコンパクトな形で見せ直す |
| [uiux-review](uiux-review/SKILL.md) | 画面のコードを使いやすさ・アクセシビリティの観点でレビューする |
| [pr-review](pr-review/SKILL.md) | 変更を、過去に見落とした観点の一覧でレビューし、指摘ごとに確かさを付けて報告する（観点はレビューのたびに育てる） |

## 使い方

```bash
git clone https://github.com/nao836/claude-skills.git ~/.claude/skills
```

Claude Code から `/commit-msg` のように呼び出すか、説明文に合う依頼をすると自動で使われる。
