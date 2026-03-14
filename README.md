# Cortex Agent → AWS Bedrock AgentCore (MCP)

Connect a Snowflake Cortex Agent to AWS Bedrock AgentCore using Snowflake's Managed MCP server with PAT authentication.

## Architecture

```
┌─────────────────┐         ┌──────────────────────────┐
│   AgentCore     │  MCP    │        Snowflake         │
│   Agent         │◄───────►│  MCP Server              │
│   (AWS)         │  (PAT)  │     └── Cortex Agent     │
└─────────────────┘         └──────────────────────────┘
        │
        ▼
┌─────────────────┐
│  AgentCore      │
│  Gateway        │
│  (API Key Auth) │
└─────────────────┘
```

## Cortex Code Skill

This repo contains a Cortex Code skill. To use it:

```bash
cortex skill add skills/expose-agent-to-agentcore
```

Then ask Cortex Code:

> "How do I expose my agent to AgentCore?"

## What's Inside

| Path | Purpose |
|------|---------|
| `skills/expose-agent-to-agentcore/SKILL.md` | Interactive skill definition (11 steps) |
| `skills/expose-agent-to-agentcore/skill_evidence.yaml` | Promotion tracking |

## Prerequisites

### Snowflake
- An existing Cortex Agent in Snowflake
- ACCOUNTADMIN role access (or equivalent privileges)
- A warehouse for query execution

### AWS
- AWS CLI installed and configured
- IAM role with permissions for `bedrock-agentcore-control` operations
- Access to an AWS region that supports Bedrock AgentCore (preview)

## Why PAT Tokens?

| Authentication Method | How It Works | AgentCore Compatible? |
|-----------------------|--------------|----------------------|
| **Snowflake OAuth** | User logs in via browser, grants consent | No - requires user interaction |
| **PAT** | Bearer token, no user interaction | Yes - works for automated agents |

## Quick Reference

| Layer | Resource | Name Pattern |
|-------|----------|-------------|
| Snowflake | MCP Server | `<DB>.<SCHEMA>.<AGENT>_MCP_SERVER` |
| Snowflake | Service User | `<AGENT>_MCP_USER` |
| Snowflake | Role | `<AGENT>_MCP_ROLE` |
| AWS | Gateway | `snowflake-<AGENT>-gateway` |
| AWS | Credential Provider | `snowflake-<AGENT>-pat-provider` |
| AWS | Gateway Target | `snowflake-<AGENT>-mcp-target` |

## Known Limitations

- **PAT Token Expiration**: Tokens expire (default 90 days). Plan for rotation.
- **AgentCore Preview**: AWS Bedrock AgentCore is in preview. APIs may change.
- **60-second timeout**: MCP operations have a timeout limit.
- **Network Policy Required**: Service users must have network policies for PAT tokens.

## Resources

- [AWS Bedrock AgentCore Documentation](https://docs.aws.amazon.com/bedrock/latest/userguide/agentcore.html)
- [Snowflake MCP Server Documentation](https://docs.snowflake.com/en/sql-reference/sql/create-mcp-server)
- [Snowflake Programmatic Access Tokens](https://docs.snowflake.com/en/user-guide/programmatic-access-tokens)
