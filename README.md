# Revommend

**Review + recommend = revommend.** Ask an AI agent to examine the evidence and tell you what it would do next.

> Revommend the open pull requests. Which can we merge today, and in what order?

The agent gives each item a verdict, explains what drove it, and distinguishes checks it ran from results others reported. The request ends with advice. You decide whether to act.

## Use it with your agent

The entire skill lives in [SKILL.md](SKILL.md). It requires no scripts, packages, API keys, or particular model.

**For agents that discover skills**, clone the repository into a skills directory supported by your agent. Run this command from that directory.

```sh
git clone https://github.com/bkrishnamachari/revommend.git revommend
```

The resulting path should be `revommend/SKILL.md`. Refresh skill discovery or start a new session if needed.

**For any agent that accepts text instructions**, attach [SKILL.md](SKILL.md) or paste its body into the conversation and ask the agent to follow it. Provide the material or give the agent access to it. An agent without a test runner can still review code and explain which checks remain unverified.

## Try it

| Request | What to expect |
| --- | --- |
| `Revommend PR #42.` | A merge decision with evidence and any required fixes. |
| `Revommend quick — is this proposal ready to send?` | The most consequential risks and a short decision. |
| `Revommend deep — does this proof establish Theorem 2?` | A comparison of the exact claims, assumptions, dependencies, and edge cases. |
| `Revommend again after the revisions.` | A status for each earlier finding and a check for regressions. |
| `Revommend these three designs for a team of two.` | A comparison using the same criteria, with a recommended choice. |

## Example review

Suppose a patch promises to preserve the order of tied results but sorts ties alphabetically. An illustrative response might read as follows.

> **Request changes · High confidence.** The new tie-breaker reverses some tied results.
>
> **Major** — In `rank.py` line 18, the sort key includes the name. Give Zoe and Ada equal scores and enter Zoe first. The new key puts Ada first. The existing test uses distinct scores, so it cannot catch this case.
>
> Sort by score alone using a stable sort. Add a regression test with those two tied entries and confirm Zoe stays first. I traced the sort key by inspection and did not run the suite.

## License

[BSD 3-Clause](LICENSE)
