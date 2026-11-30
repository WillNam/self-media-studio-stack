# Install cheat sheet

Run only the block for the tool you need. Prefer official upstream docs if commands drift.

## Beav

```bash
# macOS / Windows / Linux desktop — use official download
open https://beav.pro/download
# or latest GitHub asset
gh release view -R Jamailar/Beav --json tagName,url
```

Not installed into `~/.codex/skills`. Use the desktop app after install.

## awesome-short-drama-skills

```bash
npx skills add UnderleveledBuilder/awesome-short-drama-skills
```

Then ask the agent to recommend a stage-specific skill and install that repo:

```bash
npx skills add zenstory-ai/drama-skills
# or another repo from the curated list
```

Site: https://shortdramaskills.com

## OpenMotion

**Agent / Cloud MCP (default):**

```bash
npx skills add nexu-io/openmotion --skill openmotion
```

Trigger: `Use OpenMotion to connect Cloud MCP, then help me make a video.`

Docs: https://github.com/nexu-io/openmotion/blob/main/docs/install.md

**Optional local source:**

```bash
git -c filter.lfs.process= -c filter.lfs.smudge= -c filter.lfs.required=false \
  clone --depth 1 --single-branch --branch main https://github.com/nexu-io/openmotion.git
cd openmotion
npm ci
npm run build:studio
npm start
```

Requires a current Node toolchain; follow upstream if versions change.

## digital-human-koubo

```bash
git clone https://github.com/andyhuo520/digital-human-koubo.git
cd digital-human-koubo

mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/digital-human-koubo skills/finance-explainer ~/.codex/skills/
cp -R skills/digital-human-koubo skills/finance-explainer ~/.claude/skills/

# Codex Renoise MCP
codex mcp add renoise --url https://renoise.ai/api/public/mcp
codex mcp login renoise

# doctor (path after copy)
bash ~/.codex/skills/digital-human-koubo/scripts/doctor.sh
```

Only use photos/voices you own or have explicit rights to.

## Verify this orchestrator skill is visible

```bash
ls ~/.codex/skills/self-media-studio-stack/SKILL.md
ls ~/.claude/skills/self-media-studio-stack/SKILL.md
ls ~/.cursor/skills/self-media-studio-stack/SKILL.md
```

In chat, invoke with: `按 self-media-studio-stack 帮我选工具并安装`
