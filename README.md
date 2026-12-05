I build and operate personal AI agent setups, including [OpenClaw](https://github.com/openclaw/openclaw).

In February 2026 I filed [openclaw/openclaw#23529](https://github.com/openclaw/openclaw/issues/23529): with `sessions_spawn` in `mode=run`, a subagent's final output was delivered straight to the user channel instead of back to the spawning agent. I also shared a local workaround tested on OpenClaw 2026.2.21, in `subagent-spawn.ts` and `subagent-announce.ts`. The issue was later closed as resolved by upstream [PR #23970](https://github.com/openclaw/openclaw/pull/23970).
