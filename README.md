# Awesome AI Connectors & Agent Resources

A curated list of useful resources for connecting AI assistants and agents to external tools, data, and workflows.

This list focuses on **AI connectors, Model Context Protocol (MCP), app/plugin ecosystems, agent frameworks, integration tooling, security, and practical implementation resources**.

> **Scope:** This is not a directory of every MCP server. The goal is to surface the best places to *discover, evaluate, build, and secure* AI connections.

## Contents

- [Connector and integration directories](#connector-and-integration-directories)
- [Official platform resources](#official-platform-resources)
- [Model Context Protocol](#model-context-protocol)
- [Agent frameworks and SDKs](#agent-frameworks-and-sdks)
- [Workflow and automation platforms](#workflow-and-automation-platforms)
- [Security and governance](#security-and-governance)
- [Community lists and discovery](#community-lists-and-discovery)
- [How resources are selected](#how-resources-are-selected)
- [Contributing](#contributing)

## Connector and integration directories

- [Connector Scout](https://connectorscout.com/) — Independent, source-backed directory for comparing AI connectors across platforms, including capabilities, verification status, setup requirements, and official sources.
- [OpenAI Plugins](https://openai.com/business/plugins/) — Official directory of workflow plugins and underlying apps for ChatGPT and Codex.
- [Claude Connectors Directory](https://claude.com/docs/connectors/directory) — Anthropic's catalog of verified and reviewed MCP integrations for Claude products.
- [Official MCP Registry](https://registry.modelcontextprotocol.io/) — Community-driven registry for discovering published Model Context Protocol servers.

## Official platform resources

### OpenAI

- [Plugins in ChatGPT and Codex](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt-and-codex) — Explains plugins, apps, app templates, installation, permissions, and the Plugin Directory.
- [Apps in ChatGPT](https://help.openai.com/en/articles/11487775-connectors-in-chatgpt) — Overview of how ChatGPT connects to external tools, data, sync sources, and actions.
- [Build with the Apps SDK](https://help.openai.com/en/articles/12515353-build-with-the-apps-sdk) — Official starting point for building apps that run inside ChatGPT.
- [OpenAI Agents SDK — MCP](https://openai.github.io/openai-agents-python/mcp/) — MCP support in the OpenAI Agents SDK, including hosted, HTTP, SSE, and stdio integrations.
- [OpenAI plugin security and admin controls](https://help.openai.com/en/articles/11509118-admin-controls-security-and-compliance-for-plugins-and-apps) — Workspace controls for app access, actions, data boundaries, and approval.

### Anthropic / Claude

- [Claude connectors overview](https://claude.com/docs/connectors/overview) — How Claude connectors work across Claude.ai, Desktop, Mobile, Code, and Cowork.
- [Claude Connectors Directory](https://claude.com/docs/connectors/directory) — Verified third-party MCP integrations reviewed by Anthropic.
- [Model Context Protocol documentation](https://modelcontextprotocol.io/) — Official MCP documentation and specification.

### Google

- [Google Agent Development Kit](https://google.github.io/adk-docs/) — Open-source framework for building, evaluating, and deploying AI agents.
- [Gemini Enterprise Agent Development Kit](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/adk) — Google Cloud documentation for building enterprise agents and integrating tools.

## Model Context Protocol

- [MCP documentation](https://modelcontextprotocol.io/) — Core documentation for the open protocol.
- [MCP specification](https://modelcontextprotocol.io/specification/latest) — Current protocol specification.
- [Official MCP Registry](https://registry.modelcontextprotocol.io/) — Search published MCP servers.
- [MCP Registry API reference](https://registry.modelcontextprotocol.io/docs) — API documentation for the official registry.
- [Official MCP GitHub organization](https://github.com/modelcontextprotocol) — SDKs, specification, repositories, discussions, and related projects.
- [MCP reference servers](https://github.com/modelcontextprotocol/servers) — Reference implementations maintained by the MCP project. These are educational/reference servers rather than a production-server directory.
- [MCP authorization guide](https://modelcontextprotocol.io/docs/tutorials/security/authorization) — Official guidance on OAuth-based authorization for MCP servers.
- [MCP security best practices](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices) — Threats, attack vectors, and implementation guidance.

## Agent frameworks and SDKs

- [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/) — OpenAI's SDK for building agentic applications, including tools, handoffs, tracing, and MCP.
- [Google Agent Development Kit](https://google.github.io/adk-docs/) — Model-agnostic agent framework optimized for the Google ecosystem.
- [LangChain MCP](https://docs.langchain.com/oss/python/langchain/mcp) — Connect LangChain agents to one or more MCP servers.
- [LlamaIndex MCP](https://docs.llamaindex.ai/en/stable/module_guides/mcp/) — MCP support for LlamaIndex agents and data workflows.
- [Pydantic AI MCP](https://pydantic.dev/docs/ai/mcp/overview/) — Use MCP servers as tools in Pydantic AI agents or expose agents through MCP.

## Workflow and automation platforms

These platforms are useful when an AI workflow needs to coordinate actions across multiple business systems rather than use one connector at a time.

- [n8n](https://n8n.io/) — Workflow automation platform with AI-agent and integration capabilities.
- [Zapier](https://zapier.com/) — Automation platform connecting AI workflows with a large catalog of business apps.
- [Make](https://www.make.com/) — Visual automation platform for multi-step integrations and agent workflows.

## Security and governance

- [MCP security best practices](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices) — Official protocol-specific security guidance.
- [MCP authorization guide](https://modelcontextprotocol.io/docs/tutorials/security/authorization) — Authentication and OAuth 2.1 concepts for MCP.
- [OpenAI admin controls for plugins and apps](https://help.openai.com/en/articles/11509118-admin-controls-security-and-compliance-for-plugins-and-apps) — Enterprise controls for permissions, actions, data access, and rollout.
- [Claude Connectors Directory](https://claude.com/docs/connectors/directory) — Useful as an example of a vendor-reviewed connector distribution model.

## Community lists and discovery

Community lists can be useful for finding emerging tools, but inclusion does **not** mean a server is secure, maintained, or production-ready. Verify the source and permissions before connecting an agent to sensitive systems.

- [Awesome MCP Servers — appcypher](https://github.com/appcypher/awesome-mcp-servers) — Large community-curated list of MCP servers.
- [Awesome MCP — abordage](https://github.com/abordage/awesome-mcp) — Automatically maintained list of MCP servers, clients, frameworks, and related projects.
- [MCP reference servers](https://github.com/modelcontextprotocol/servers) — Official reference implementations and links to additional MCP resources.
- [Axorail](https://axorail.com/servers/) — Distinguishes remote MCP endpoint responses from package registry checks and shows dated protocol telemetry, OAuth 2.1 discovery, and tool-schema token footprints.

## How resources are selected

A resource should meet most of these criteria:

1. **Useful:** Helps people discover, evaluate, build, deploy, or secure AI connections.
2. **Relevant:** Directly related to connectors, MCP, agent tooling, integration workflows, or governance.
3. **Maintained:** Shows evidence of current maintenance or comes from an authoritative publisher.
4. **Transparent:** Clearly identifies the organization or maintainers behind it.
5. **Non-duplicative:** Adds something meaningfully different from resources already listed.
6. **Safe to recommend:** Does not make unsupported security, compatibility, or capability claims.

For connector directories and community server lists, inclusion here is **not an endorsement of every integration they contain**.

## Contributing

Contributions are welcome.

Before submitting a resource, read [CONTRIBUTING.md](CONTRIBUTING.md). You can:

- Open a resource suggestion issue.
- Submit a pull request.
- Flag a stale, broken, or misleading resource.
- Suggest a better official source.

Please prefer **primary documentation and maintained projects** over SEO pages, affiliate roundups, or thin directories.

## About

This list is maintained as an independent community resource related to [Connector Scout](https://connectorscout.com/), a source-backed directory for comparing AI connections across ChatGPT, Claude, Gemini, and other AI platforms.

Connector Scout is independent and is not affiliated with OpenAI, Anthropic, Google, the Model Context Protocol project, or the other resources listed here.

---

If this list is useful, consider starring the repository or contributing a resource.
