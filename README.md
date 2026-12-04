# Juan Utrera

Applied AI engineer in Madrid. I build multi-agent systems and coding-agent workflows, and the evals that tell me whether they work.

I work daily with Codex, Claude Code, GitHub Copilot and OpenCode.

## Selected work

| Project | What it is | Measured |
|---|---|---|
| [**overhaul**](https://github.com/jupiutrera/overhaul) | A Claude Code plugin that audits and redesigns the UI of a whole web app with coordinated groups of agents: auditors, verifiers that try to refute each finding, three designers, implementers. | Found 79 of 82 flaws planted in a test app and 34 of 37 in a landing page. Cutting each agent to the tools it needs took its starting context from 35k tokens to 7k. |
| [**open-chess**](https://github.com/jupiutrera/open-chess) | A free chess training app for web and Android, written mostly by coding agents under a written rule file and CI gates. [How it is built](https://github.com/jupiutrera/open-chess/blob/main/docs/built-with-agents.md). | 19k lines of TypeScript, 42 unit test files and 17 end-to-end flows, 47 merged PRs and 16 releases in its first three weeks. |
| [**lichess-mcp**](https://github.com/jupiutrera/lichess-mcp) | An MCP server that gives a coding agent read-only access to Lichess: players, games, engine evaluations, opening statistics, endgame tablebases. Published on npm and in the official MCP Registry, and installable as a Claude Code plugin. | 20 questions graded against the live API: 20/20 with the server against 4/20 (Sonnet 5.5) and 3/20 (Haiku 5.5) with no tools. A skill teaching the chess around the tools cost up to 3.8× more and gained nothing; moving those steps into the server took Haiku from 29/30 to 30/30 on a harder set, for 37 % less. |
| [**laya-vs-jev**](https://github.com/jupiutrera/laya-vs-jev) | A calibration eval: when a model says 90 %, is it right 9 times out of 10? Three models, the same 2,000 decisions, every raw answer stored. | ECE of 0.036, 0.175 and 0.213 as shipped. The same answers score from 0.021 to 0.169 depending on how ECE is computed. Recomputed in CI. |

Also here: [kartlab](https://github.com/jupiutrera/kartlab), a kart that learns to drive with PPO on a laptop CPU and completes three clean laps on all 20 held-out tracks.

## Contact

[LinkedIn](https://www.linkedin.com/in/juanutrera)
