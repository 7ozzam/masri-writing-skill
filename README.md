![Masri Writing — الكتابة بالمصري (Natural Egyptian Arabic for Apps, Scripts & Captions)](assets/cover.jpg)

# Masri Writing Skill | الكتابة بالمصري

An open-source Agent Skill for writing, editing, and translating natural Egyptian Arabic (عامية مصرية). It adapts to the reader and the format, from a one-line app error to a work message, social post, spoken script, or speech-to-text transcript and video captions.

لو عايز تكتب بالمصري أو تراجع كلام حاسس إنه مترجم حرفي — أو تنظّف تفريغ صوتي (transcript) وكابشنز لفيديو بالمصري — استخدم مهارة `masri-writing`. بتظبط صياغة الكلام على حسب مين هيقراه وبتحافظ على المعنى والتفاصيل.

## Share this with your agent

> Install and use the `masri-writing` skill from https://github.com/7ozzam/masri-writing-skill. Install it for this project if your agent supports skills. If you can only read files, open `skills/masri-writing/SKILL.md` and follow its instructions and linked references for this task.

Add the actual writing task to the same message. A repo link lets an agent find the skill. Installation requires a client that can fetch the files and write to its skill directory.

## Install from a terminal

From the project where you want to use it, run this command with [the Skills CLI](https://github.com/vercel-labs/skills). The installer will let you choose your agent.

```sh
npx skills add 7ozzam/masri-writing-skill --skill masri-writing
```

You can target Codex, Claude Code, or Cursor by passing `--agent codex`, `--agent claude-code`, or `--agent cursor`. Add `--global` for a personal installation across projects. To preview available skills before installing:

```sh
npx skills add 7ozzam/masri-writing-skill --list
```

For manual installation, copy the whole [`skills/masri-writing/`](skills/masri-writing/) folder into your client’s skill directory. The folder uses the [Agent Skills format](https://agentskills.io/specification) and includes the linked references. In a chat without skill installation, share [SKILL.md](skills/masri-writing/SKILL.md) and the [reference files](skills/masri-writing/references/), then ask the agent to follow them for the task.

## Try it

> Use `masri-writing` to rewrite this in everyday Egyptian Arabic for a customer who can retry immediately: «تعذّر رفع الملف الذي اخترته. يُرجى المحاولة مرة أخرى.»

Example result:

> ما قدرناش نرفع الملف. جرّب تاني.

For your own task, include the audience, where the text appears, and any facts or terms the wording should preserve. For app copy, include the surrounding string, placeholders, and house style if available.

## Contributing and license

Egyptian Arabic varies across speakers and contexts. When proposing a wording change, include the intended reader, the situation, and an example. Use synthetic examples or text you have permission to share.

[MIT](LICENSE). The editing approach was informed by the supplied Egyptian Arabic humanizer and the [original Humanizer project](https://github.com/blader/humanizer).
