# Connect Snowflake Cortex Agent to AWS Bedrock AgentCore via MCP

This guide walks you through exposing a Snowflake Cortex Agent to AWS Bedrock AgentCore using Snowflake's Managed MCP (Model Context Protocol) server.

## Overview

AWS Bedrock AgentCore allows you to deploy and operate AI agents at scale. By creating an MCP server in Snowflake that wraps your Cortex Agent, AgentCore agents can interact with your Snowflake data and capabilities.

## Why Programmatic Access Tokens (PAT)?

Unlike browser-based integrations (like Quick Suite), AgentCore requires **programmatic, machine-to-machine authentication**. Here's why PAT tokens are the right choice:

| Authentication Method | How It Works | AgentCore Compatible? |
|-----------------------|--------------|----------------------|
| **Snowflake OAuth** | User logs in via browser, grants consent | ❌ No - requires user interaction |
| **Programmatic Access Token (PAT)** | Bearer token, no user interaction | ✅ Yes - works for automated agents |

Snowflake's OAuth implementation uses a 3-legged flow that requires user browser consent. Since AgentCore agents need to call the MCP server autonomously (without a user clicking through login screens), PAT tokens provide the necessary machine-to-machine authentication.

### PAT Token Security Considerations

- **Expiration**: PAT tokens have configurable expiration (default 90 days, max 365 days)
- **Role Restriction**: Tokens are bound to a specific Snowflake role, limiting their permissions
- **Network Policy**: Service users require network policies, allowing you to restrict access by IP
- **Rotation**: Plan for regular token rotation before expiration

## Prerequisites

Before you begin, ensure you have:

### Snowflake Requirements
- An existing Cortex Agent in Snowflake
- ACCOUNTADMIN role access (or equivalent privileges to create MCP servers, users, roles, and policies)
- A warehouse for query execution

### AWS Requirements
- AWS CLI installed and configured
- IAM role with permissions for `bedrock-agentcore-control` operations
- Access to an AWS region that supports Bedrock AgentCore (preview)

> **Note**: AWS Bedrock AgentCore is currently in preview. APIs and functionality may change.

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

## Step-by-Step Guide

### Step 1: Identify Your Agent

First, locate your Cortex Agent:

```sql
SHOW AGENTS IN ACCOUNT;
```

Note the following values:
- **Database**: The database containing your agent
- **Schema**: The schema containing your agent
- **Agent Name**: Your Cortex Agent name
- **Account**: Your Snowflake account identifier (e.g., `abc12345`)
- **Warehouse**: The warehouse to use for query execution

### Step 2: Create the MCP Server

Create an MCP server that exposes your Cortex Agent:

```sql
USE ROLE ACCOUNTADMIN;

CREATE OR REPLACE MCP SERVER <DATABASE>.<SCHEMA>.<AGENT>_MCP_SERVER
  FROM SPECIFICATION $$
    tools:
      - title: "<AGENT>"
        name: "<AGENT>"
        type: "CORTEX_AGENT_RUN"
        identifier: "<DATABASE>.<SCHEMA>.<AGENT>"
        description: "Cortex Agent exposed via MCP"
  $$;
```

Verify the server was created:

```sql
SHOW MCP SERVERS IN SCHEMA <DATABASE>.<SCHEMA>;
```

### Step 3: Create Service User

Create a dedicated service user for AgentCore:

```sql
CREATE USER IF NOT EXISTS <AGENT>_MCP_USER
    TYPE = SERVICE
    COMMENT = 'Service user for AgentCore MCP access';
```

### Step 4: Set Up Network Policy

Service users require a network policy to use PAT tokens:

```sql
-- Create network rule (adjust CIDR for production)
CREATE OR REPLACE NETWORK RULE <AGENT>_AWS_NETWORK_RULE
    TYPE = IPV4
    VALUE_LIST = ('0.0.0.0/0')
    MODE = INGRESS
    COMMENT = 'Network rule for AgentCore access';

-- Create and attach network policy
CREATE OR REPLACE NETWORK POLICY <AGENT>_MCP_NETWORK_POLICY
    ALLOWED_NETWORK_RULE_LIST = ('<AGENT>_AWS_NETWORK_RULE')
    COMMENT = 'Network policy for AgentCore PAT access';

ALTER USER <AGENT>_MCP_USER SET NETWORK_POLICY = '<AGENT>_MCP_NETWORK_POLICY';
```

> **Security Note**: In production, restrict the `VALUE_LIST` to specific AWS IP ranges for your region.

### Step 5: Create Authentication Policy

Enable PAT authentication:

```sql
CREATE OR REPLACE AUTHENTICATION POLICY <AGENT>_MCP_AUTH_POLICY
    AUTHENTICATION_METHODS = ('PROGRAMMATIC_ACCESS_TOKEN')
    PAT_POLICY = (
        DEFAULT_EXPIRY_IN_DAYS = 90,
        MAX_EXPIRY_IN_DAYS = 365,
        NETWORK_POLICY_EVALUATION = ENFORCED_REQUIRED
    )
    COMMENT = 'Auth policy for AgentCore PAT access';

ALTER USER <AGENT>_MCP_USER SET AUTHENTICATION POLICY = <AGENT>_MCP_AUTH_POLICY;
```

### Step 6: Create Role and Generate PAT Token

```sql
-- Create role
CREATE ROLE IF NOT EXISTS <AGENT>_MCP_ROLE
    COMMENT = 'Role for AgentCore MCP access';

-- Grant role to service user
GRANT ROLE <AGENT>_MCP_ROLE TO USER <AGENT>_MCP_USER;

-- Generate PAT token
ALTER USER <AGENT>_MCP_USER ADD PROGRAMMATIC ACCESS TOKEN <AGENT>_MCP_PAT
    EXPIRATION_TIME_IN_DAYS = 90
    ROLE = <AGENT>_MCP_ROLE
    COMMENT = 'PAT for AgentCore MCP access';
```

> **Important**: The token is displayed only once. Copy and store it securely!

### Step 7: Grant Required Permissions

```sql
GRANT USAGE ON DATABASE <DATABASE> TO ROLE <AGENT>_MCP_ROLE;
GRANT USAGE ON SCHEMA <DATABASE>.<SCHEMA> TO ROLE <AGENT>_MCP_ROLE;
GRANT USAGE ON MCP SERVER <DATABASE>.<SCHEMA>.<AGENT>_MCP_SERVER TO ROLE <AGENT>_MCP_ROLE;
GRANT USAGE ON AGENT <DATABASE>.<SCHEMA>.<AGENT> TO ROLE <AGENT>_MCP_ROLE;
GRANT USAGE ON WAREHOUSE <WAREHOUSE> TO ROLE <AGENT>_MCP_ROLE;
GRANT SELECT ON ALL TABLES IN SCHEMA <DATABASE>.<SCHEMA> TO ROLE <AGENT>_MCP_ROLE;
```

Additional grants if needed:

```sql
-- If agent uses a semantic model stage:
GRANT READ ON STAGE <DATABASE>.<SCHEMA>.<STAGE_NAME> TO ROLE <AGENT>_MCP_ROLE;

-- If agent uses Cortex Search:
GRANT USAGE ON CORTEX SEARCH SERVICE <DATABASE>.<SCHEMA>.<SERVICE_NAME> TO ROLE <AGENT>_MCP_ROLE;
```

### Step 8: Create AgentCore Gateway

```bash
aws bedrock-agentcore-control create-gateway \
    --name "snowflake-<AGENT>-gateway" \
    --description "Gateway for Snowflake Cortex Agent" \
    --role-arn "<GATEWAY_IAM_ROLE_ARN>" \
    --protocol-type MCP \
    --authorizer-type NONE \
    --authorizer-configuration '{}' \
    --region <AWS_REGION>
```

Save the `gatewayId` from the output.

### Step 9: Create Credential Provider

Store your PAT token:

```bash
aws bedrock-agentcore-control create-api-key-credential-provider \
    --name "snowflake-<AGENT>-pat-provider" \
    --api-key "<YOUR_PAT_TOKEN>" \
    --region <AWS_REGION>
```

Save the `credentialProviderArn` from the output.

### Step 10: Create Gateway Target

```bash
aws bedrock-agentcore-control create-gateway-target \
    --gateway-identifier "<GATEWAY_ID>" \
    --name "snowflake-<AGENT>-mcp-target" \
    --description "Snowflake MCP Server target" \
    --target-configuration '{
        "mcp": {
            "openApiSchema": {
                "inlinePayload": "{\"openapi\":\"3.0.0\",\"info\":{\"title\":\"Snowflake MCP\",\"version\":\"1.0\"},\"servers\":[{\"url\":\"https://<ACCOUNT>.snowflakecomputing.com/api/v2/databases/<DATABASE>/schemas/<SCHEMA>/mcp-servers/<AGENT>_MCP_SERVER\"}],\"paths\":{}}"
            }
        }
    }' \
    --credential-provider-configurations '[{
        "credentialProviderType": "API_KEY",
        "credentialProvider": {
            "apiKeyCredentialProvider": {
                "providerArn": "<CREDENTIAL_PROVIDER_ARN>",
                "credentialParameterName": "Authorization",
                "credentialPrefix": "Bearer ",
                "credentialLocation": "HEADER"
            }
        }
    }]' \
    --region <AWS_REGION>
```

### Step 11: Verify the Connection

```bash
# Check gateway status
aws bedrock-agentcore-control get-gateway \
    --gateway-identifier "<GATEWAY_ID>" \
    --region <AWS_REGION>

# Check target status
aws bedrock-agentcore-control get-gateway-target \
    --gateway-identifier "<GATEWAY_ID>" \
    --target-id "<TARGET_ID>" \
    --region <AWS_REGION>
```

## Quick Reference

### Resources Created

| Layer | Resource | Name |
|-------|----------|------|
| Snowflake | MCP Server | `<DATABASE>.<SCHEMA>.<AGENT>_MCP_SERVER` |
| Snowflake | Service User | `<AGENT>_MCP_USER` |
| Snowflake | Role | `<AGENT>_MCP_ROLE` |
| Snowflake | PAT Token | `<AGENT>_MCP_PAT` |
| AWS | Gateway | `snowflake-<AGENT>-gateway` |
| AWS | Credential Provider | `snowflake-<AGENT>-pat-provider` |
| AWS | Gateway Target | `snowflake-<AGENT>-mcp-target` |

### Key URLs

| URL Type | Template |
|----------|----------|
| MCP Server Endpoint | `https://<ACCOUNT>.snowflakecomputing.com/api/v2/databases/<DATABASE>/schemas/<SCHEMA>/mcp-servers/<AGENT>_MCP_SERVER` |

## Known Limitations

- **PAT Token Expiration**: Tokens expire (default 90 days). Plan for rotation.
- **AgentCore Preview**: AWS Bedrock AgentCore is in preview. APIs may change.
- **60-second timeout**: MCP operations have a timeout limit.
- **Network Policy Required**: Service users must have network policies for PAT tokens.

## Troubleshooting

### PAT Token Generation Fails

```sql
-- Verify user has network policy
DESCRIBE USER <AGENT>_MCP_USER;

-- Check authentication policy
DESCRIBE AUTHENTICATION POLICY <AGENT>_MCP_AUTH_POLICY;
```

### Gateway Target Status "FAILED"

- Verify PAT token is correct and not expired
- Check MCP server exists and has proper grants
- Verify credential provider ARN is correct

### Permission Denied

```sql
-- Check role grants
SHOW GRANTS TO ROLE <AGENT>_MCP_ROLE;

-- Verify MCP server grants
SHOW GRANTS ON MCP SERVER <DATABASE>.<SCHEMA>.<AGENT>_MCP_SERVER;
```

## Token Rotation

When your PAT token approaches expiration:

```sql
-- Generate new token
ALTER USER <AGENT>_MCP_USER ADD PROGRAMMATIC ACCESS TOKEN <AGENT>_MCP_PAT_V2
    EXPIRATION_TIME_IN_DAYS = 90
    ROLE = <AGENT>_MCP_ROLE;

-- Update AWS credential provider
aws bedrock-agentcore-control update-api-key-credential-provider \
    --name "snowflake-<AGENT>-pat-provider" \
    --api-key "<NEW_PAT_TOKEN>" \
    --region <AWS_REGION>

-- Remove old token
ALTER USER <AGENT>_MCP_USER DROP PROGRAMMATIC ACCESS TOKEN <AGENT>_MCP_PAT;
```

## Cleanup

### Remove AWS Resources

```bash
aws bedrock-agentcore-control delete-gateway-target \
    --gateway-identifier "<GATEWAY_ID>" \
    --target-id "<TARGET_ID>" \
    --region <AWS_REGION>

aws bedrock-agentcore-control delete-api-key-credential-provider \
    --name "snowflake-<AGENT>-pat-provider" \
    --region <AWS_REGION>

aws bedrock-agentcore-control delete-gateway \
    --gateway-identifier "<GATEWAY_ID>" \
    --region <AWS_REGION>
```

### Remove Snowflake Resources

```sql
ALTER USER <AGENT>_MCP_USER DROP PROGRAMMATIC ACCESS TOKEN <AGENT>_MCP_PAT;
DROP MCP SERVER IF EXISTS <DATABASE>.<SCHEMA>.<AGENT>_MCP_SERVER;
DROP USER IF EXISTS <AGENT>_MCP_USER;
DROP ROLE IF EXISTS <AGENT>_MCP_ROLE;
DROP NETWORK POLICY IF EXISTS <AGENT>_MCP_NETWORK_POLICY;
DROP NETWORK RULE IF EXISTS <AGENT>_AWS_NETWORK_RULE;
DROP AUTHENTICATION POLICY IF EXISTS <AGENT>_MCP_AUTH_POLICY;
```

## Additional Resources

- [AWS Bedrock AgentCore Documentation](https://docs.aws.amazon.com/bedrock/latest/userguide/agentcore.html)
- [Snowflake MCP Server Documentation](https://docs.snowflake.com/en/sql-reference/sql/create-mcp-server)
- [Snowflake Programmatic Access Tokens](https://docs.snowflake.com/en/user-guide/programmatic-access-tokens)
