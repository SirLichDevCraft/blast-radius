# Blast Radius

**See who a small code change will affect before you make it.**

Switching a default from daily to weekly sounds like a one-line edit. Which existing users will notice?

## Try it in Codex

> $blast-radius Map the impact of changing the digest default to weekly. Include admin flows and give me the smallest useful test plan.

### Example result

| User state | Expected result | Evidence |
| --- | --- | --- |
| No preference | Weekly | `jobs.js` falls back when frequency is absent |
| Saved daily | Daily | The stored value wins |
| Admin reset | Weekly on reschedule | `admin.js` clears preferences |

**Check first** · Confirm the scheduler accepts `weekly`. Exercise all three states, including reset.

## How it works

Describe the proposed behavior and constraints in a checkout. The agent follows callers, stored data and user flows, marking unverified effects separately. It makes no edits.

## Install

Clone this agent skill, then start a new Codex session in the project you want to inspect.

```sh
git clone https://github.com/SirLichDevCraft/blast-radius.git ~/.agents/skills/blast-radius
```

[Read the skill](SKILL.md) · [Pair with Feature Graveyard](https://github.com/SirLichDevCraft/feature-graveyard) · [Intent Translator](https://github.com/SirLichDevCraft/intent-translator)
