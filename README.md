# Hujiao Wangguan Style Writing Skill

A shareable Codex skill for turning raw materials into Chinese short-video scripts in a "呼叫网管 / 网管体" style.

The skill is optimized for:

- gaming news and community events
- strong opening hooks
- high-energy narration with clear logic
- 2 to 4 minute spoken scripts by default
- fact-grounded hype instead of empty exaggeration

## Repository Structure

```text
skills/
  hujiao-wangguan-style-writing/
    SKILL.md
    agents/openai.yaml
    references/author-profile.md
```

## Install

Copy the skill folder into your local Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R skills/hujiao-wangguan-style-writing ~/.codex/skills/
```

Then start a new Codex conversation and use prompts such as:

- `按网管体写一版`
- `用呼叫网管风格把这些素材写成视频文案`
- `把这段普通资讯改成更像呼叫网管的开头`

## What This Skill Tries To Do

- turn scattered materials into one coherent story line
- keep the final script sounding like finished narration instead of a research memo
- preserve chronology and spoken logic
- avoid leaking source-collector language like `据某站报道` or `按几篇新闻来看`
- use high-intensity words such as `离谱` and `魔幻` more deliberately

## Included Files

- `skills/hujiao-wangguan-style-writing/SKILL.md`
  The main workflow and output rules.
- `skills/hujiao-wangguan-style-writing/references/author-profile.md`
  The extracted style profile and word-choice guidance.
- `skills/hujiao-wangguan-style-writing/agents/openai.yaml`
  Basic UI metadata for the skill.

## Notes

- This repository currently contains one skill, but the `skills/` layout makes it easy to add more shareable skills later.
- The current version was iterated through live drafting tests, especially around pacing, chronology, and avoiding source-note phrasing in final scripts.
