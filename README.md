# AGENTS.md

English | [简体中文](README.zh.md)

An `AGENTS.md` template for AI coding tools. It sets Simplified Chinese as the working language and defines an optional workflow for implementing, reviewing, and testing changes.

## Setup

Place [AGENTS.md](AGENTS.md) at the root of your project. If the project already has an `AGENTS.md`, merge the rules you want to keep. The template is a set of instructions, not an installable skill.

## Usage

Edit the value of `闭环模式` in `AGENTS.md`. Keep the field name intact so a configured hook can read it.

- `off` (default): skip the workflow and its hook. The language rule still applies.
- `ask`: if the first review finds issues, confirm the scope of fixes once, then continue automatically.
- `auto`: verify findings, fix confirmed issues, and retest without pausing for scope approval.

Even in `auto` mode, the agent flags unclear requirements or design decisions instead of changing them without confirmation.

With `ask` or `auto` enabled, give the agent a task and the expected behavior:

```text
Fix the duplicate submission after a network timeout. Verify that retrying creates only one order.
```

## Workflow

- Make a focused change and smoke-test the main user flow.
- Have an independent, read-only agent review the change. Verify suspected runtime issues before fixing them. Request a second review if the first round led to code changes.
- Run final checks on a real device or emulator for mobile apps. For other projects, use existing tests, local runs, or end-to-end checks. Report results and anything left unverified.

The workflow references [conservative-code-edits](https://github.com/addxing/conservative-code-edits), [review-code](https://github.com/addxing/review-code), [device-verification](https://github.com/addxing/device-verification), and [replicate-android-feature](https://github.com/addxing/replicate-android-feature) for Android feature ports. Set up the skills you need separately. Independent reviews require subagent support. This repository does not include a hook.

## Files

- [AGENTS.md](AGENTS.md): the rules, verification steps, and retry limits in Chinese.
- `README.md` and `README.zh.md`: English and Chinese usage guides.
