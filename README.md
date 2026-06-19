# Exam Cram Notes Skill

A Codex skill for turning course materials such as PDFs, slides, lecture notes, and study guides into concise exam-cram Markdown notes.

It is designed for notes students can scan the night before an exam: short, complete, formula-friendly, and focused on definitions, formulas, algorithms, comparisons, pitfalls, and likely exam questions.

## Install

Copy the skill folder into your Codex skills directory:

```bash
cp -R exam-cram-notes ~/.codex/skills/
```

Then ask Codex for things like:

```text
Use $exam-cram-notes to generate a concise exam-cram note from these course PDFs.
```

## Contents

- `exam-cram-notes/SKILL.md` - the skill instructions
- `exam-cram-notes/agents/openai.yaml` - UI metadata
