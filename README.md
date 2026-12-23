# ZuvoSign Agent Skill

A skill that tells an AI agent when and how to use ZuvoSign: send PDFs for e-signature, follow up on signature
requests, get the signed PDF and check signed PDFs. The tools come from the ZuvoSign MCP server
(`https://api.zuvosign.com/mcp`), which the person connects to their own account.

## Use it

- Claude Code: copy the `zuvosign` folder into `~/.claude/skills/` (or a project's `.claude/skills/`).
- Apps that take skills as uploads: upload the `zuvosign` folder as a ZIP.

Connect the MCP server too, for example `claude mcp add --transport http zuvosign https://api.zuvosign.com/mcp`.

## More

- Guide: https://zuvosign.com/integrations/ai-assistants
- Privacy: https://zuvosign.com/legal/privacy
- Support: hello@zuvosign.com
