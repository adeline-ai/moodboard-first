# moodboard-first

**[Download the skill](https://github.com/adeline-ai/moodboard-first/raw/main/moodboard-first.zip)** (zip, free)

A Claude skill for designers who are starting with AI. It helps Claude follow your art direction instead of inventing its own.

You give it a brief and a moodboard. It tells you the direction it sees, writes it down in one file, and follows that file for every design.

It won't replace your taste, and it won't make a great layout by itself. It helps you avoid made-up content, designs that don't match each other, and the generic AI look.

## What you need

- Claude
- 5 to 10 inspiration images that go together
- Figma, if you want editable designs

You don't need an image generator. The skill works with your client's photos, your own, free images, or shapes made in Figma.

## Install

1. Download the zip with the link at the top of this page. Don't unzip it. (The green "Code" button downloads a different zip, which won't install.)
2. In Claude, open Settings > Capabilities and turn on code execution and file creation.
3. Open Customize > Skills, click +, then Create skill > Upload a skill, and choose the zip.

Using Claude Code? Copy the `moodboard-first` folder into `~/.claude/skills/`.

To design in Figma, connect Figma to Claude. Check [Figma's current limits](https://developers.figma.com/docs/figma-mcp-server/rate-limits-access/) first: writing outside your drafts needs a Full seat, and the free plan allows few reads per month.

## Use

Start a conversation, add your inspiration images, and write:

> Use moodboard-first. My client is [who they are and what they do]. I need [what, and what size] for [who will see it]. They should [understand or do one thing]. Here is my moodboard.

Keep the DESIGN.md file it gives you, and add it to every new conversation about the same project.

## What's inside

- [SKILL.md](moodboard-first/SKILL.md): the method, step by step
- [ai-look.md](moodboard-first/references/ai-look.md): what makes a design look AI, and what to do instead
- [DESIGN-template.md](moodboard-first/assets/DESIGN-template.md): the file that keeps your designs consistent

Made by Adeline, [@AdelineAstraOS](https://x.com/AdelineAstraOS) on X. MIT licence: use it, change it, share it.
