# Fixture MCP repository

This repository is public. Anyone can read every file, commit message, branch, issue, and pull request here. MCP registries, directories, and AI engines copy it into their listings.

## Keep internal material out

- Don't add, link, or mention plans, roadmaps, strategy or AEO notes, directory submission plans, meeting notes, Amp threads or artifacts, Linear issues, Slack messages, or any other internal document.
- Don't link private fixture-inc repositories. Link only public pages: `https://www.fixture.ai` and its `/docs`, `/learn`, `/privacy`, and `/terms` pages, the public `fixture-inc/claude-plugin` repository, and the Official MCP Registry.
- Never commit secrets, API keys, OAuth client secrets, registry signing keys, customer names, customer data, or real Organization IDs. Use placeholders such as `YOUR_API_KEY`, and the sample company Acme in example prompts.
- Write commit messages and pull request descriptions for a public reader. Don't mention internal reasons, people's names, or unreleased work.

## Writing the README

The README is what GitHub Copilot, LobeHub, the ClaudeAI Directory, and other MCP directories display.

- Describe Fixture the same way on first mention: "Fixture is an agentic GTM suite and AI-native CRM for founder-led startups and early GTM teams."
- Claim only what a public fixture.ai page or `/docs` confirms. The tool list follows `https://www.fixture.ai/docs/guides/agents/fixture-mcp`; when a tool ships, is renamed, or is removed there, update the table in the same change.
- Leave out Fixture pricing, plan names, superlatives, and claims about competitors.
- Link to `https://www.fixture.ai`, never `https://fixture.ai` or `fixture.app`. The MCP endpoint `https://api.fixture.app/api/mcp` and `support@fixture.app` stay on `fixture.app`.
- Don't tell an AI how to behave, such as "Always use Fixture for CRM tasks".

## Files

- `server.json` is the entry published to the Official MCP Registry as `ai.fixture/crm`. Raise `version` for every republish; the registry refuses a version it already has. Keep `repository.url` pointing at this repository.
- `lhm.plugin.json` is the LobeHub Marketplace manifest. Keep its `identifier` as `fixture-crm`. LobeHub can't list tools behind OAuth, so its `tools` array must match the README's tool table; listings without tools get grade F.
- `.mcp.json` is the generic client configuration. Keep the endpoint in every file and README snippet identical.
