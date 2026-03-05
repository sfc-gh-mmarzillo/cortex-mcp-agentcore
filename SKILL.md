---
name: expose-agent-to-agentcore
description: "Expose a Cortex Agent to AWS Bedrock AgentCore via Snowflake Managed MCP. Use when: user wants to connect agent to AgentCore, set up MCP server for Bedrock, integrate Snowflake with AWS AgentCore, enable PAT token auth for AgentCore MCP. Triggers: agentcore, bedrock agentcore, MCP server, expose agent, aws bedrock, agentcore gateway."
---

# Expose Cortex Agent to AWS Bedrock AgentCore

Exposes an existing Snowflake Cortex Agent to AWS Bedrock AgentCore via Snowflake Managed MCP (Model Context Protocol) using Programmatic Access Token (PAT) authentication.

## Prerequisites

- An existing Cortex Agent in Snowflake
- ACCOUNTADMIN role access (or equivalent privileges)
- AWS CLI configured with appropriate permissions for bedrock-agentcore-control
- AWS region that supports Bedrock AgentCore (preview)

## Why PAT Token Authentication?

AgentCore agents need to call Snowflake MCP Server programmatically without user interaction. Snowflake OAuth requires 3-legged authorization (user browser consent), which doesn't work for automated agents. PAT tokens provide machine-to-machine authentication via Bearer tokens.

## Workflow

### Step 1: Gather Information

**Ask user for the following:**

```
To expose your agent to AWS Bedrock AgentCore, provide:

1. DATABASE     : Database containing your agent
2. SCHEMA       : Schema containing your agent
3. AGENT        : Your Cortex Agent name
4. ACCOUNT      : Snowflake account identifier (e.g., abc12345)
5. WAREHOUSE    : Warehouse for query execution
6. AWS_REGION   : AWS region for AgentCore (e.g., us-east-1)
```

If user doesn't know their agent location, suggest:
```sql
SHOW AGENTS IN ACCOUNT;
```

**Store values as:**
- `<DATABASE>` - Database name
- `<SCHEMA>` - Schema name
- `<AGENT>` - Agent name
- `<ACCOUNT>` - Account identifier
- `<WAREHOUSE>` - Warehouse name
- `<AWS_REGION>` - AWS region

**Stop**: Confirm all values before proceeding.

---

### Step 2: Create MCP Server

**Execute:**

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

**Verify creation:**
```sql
SHOW MCP SERVERS IN SCHEMA <DATABASE>.<SCHEMA>;
```

---

### Step 3: Create Service User for AgentCore

Create a dedicated service user for AgentCore access:

```sql
CREATE USER IF NOT EXISTS <AGENT>_MCP_USER
    TYPE = SERVICE
    COMMENT = 'Service user for AgentCore MCP access to <AGENT>';
```

---

### Step 4: Create Network Policy (Required for PAT)

Service users require a network policy to generate PAT tokens. Create one that allows AWS IP ranges:

```sql
-- Create network rule for AWS (adjust CIDR as needed for your AWS region)
CREATE OR REPLACE NETWORK RULE <AGENT>_AWS_NETWORK_RULE
    TYPE = IPV4
    VALUE_LIST = ('0.0.0.0/0')  -- Restrict this to AWS IP ranges in production
    MODE = INGRESS
    COMMENT = 'Network rule for AgentCore access';

-- Create network policy
CREATE OR REPLACE NETWORK POLICY <AGENT>_MCP_NETWORK_POLICY
    ALLOWED_NETWORK_RULE_LIST = ('<AGENT>_AWS_NETWORK_RULE')
    COMMENT = 'Network policy for AgentCore PAT access';

-- Attach to user
ALTER USER <AGENT>_MCP_USER SET NETWORK_POLICY = '<AGENT>_MCP_NETWORK_POLICY';
```

**Note**: In production, restrict the CIDR to specific AWS IP ranges for your region.

---

### Step 5: Create Authentication Policy

Enable PAT authentication for the service user:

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

---

### Step 6: Create Role and Generate PAT Token

Create a role for MCP access and generate the PAT token:

```sql
-- Create dedicated role
CREATE ROLE IF NOT EXISTS <AGENT>_MCP_ROLE
    COMMENT = 'Role for AgentCore MCP access to <AGENT>';

-- Grant role to service user
GRANT ROLE <AGENT>_MCP_ROLE TO USER <AGENT>_MCP_USER;

-- Generate PAT token (valid for 90 days)
ALTER USER <AGENT>_MCP_USER ADD PROGRAMMATIC ACCESS TOKEN <AGENT>_MCP_PAT
    EXPIRATION_TIME_IN_DAYS = 90
    ROLE = <AGENT>_MCP_ROLE
    COMMENT = 'PAT for AgentCore MCP access';
```

**Important**: The token will be displayed once. Copy and save it securely!

**Present token instructions to user:**

```
PROGRAMMATIC ACCESS TOKEN GENERATED
====================================

Save this token securely - it will not be shown again!

PAT_TOKEN: <displayed_token_value>

You will need this token for AWS AgentCore configuration.
```

**Stop**: Ensure user has copied the PAT token before proceeding.

---

### Step 7: Grant Permissions

**Review these grants with the user before executing:**

```sql
-- Grant MCP server and agent access to the role
GRANT USAGE ON DATABASE <DATABASE> TO ROLE <AGENT>_MCP_ROLE;
GRANT USAGE ON SCHEMA <DATABASE>.<SCHEMA> TO ROLE <AGENT>_MCP_ROLE;
GRANT USAGE ON MCP SERVER <DATABASE>.<SCHEMA>.<AGENT>_MCP_SERVER TO ROLE <AGENT>_MCP_ROLE;
GRANT USAGE ON AGENT <DATABASE>.<SCHEMA>.<AGENT> TO ROLE <AGENT>_MCP_ROLE;
GRANT USAGE ON WAREHOUSE <WAREHOUSE> TO ROLE <AGENT>_MCP_ROLE;
GRANT SELECT ON ALL TABLES IN SCHEMA <DATABASE>.<SCHEMA> TO ROLE <AGENT>_MCP_ROLE;
```

**Optional grants (ask user if needed):**

```sql
-- If agent uses a semantic model stage:
GRANT READ ON STAGE <DATABASE>.<SCHEMA>.<STAGE_NAME> TO ROLE <AGENT>_MCP_ROLE;

-- If agent uses Cortex Search:
GRANT USAGE ON CORTEX SEARCH SERVICE <DATABASE>.<SCHEMA>.<SERVICE_NAME> TO ROLE <AGENT>_MCP_ROLE;
```

**Stop**: Get explicit approval before granting.

---

### Step 8: Create AWS AgentCore Gateway

Create the gateway using AWS CLI:

```bash
aws bedrock-agentcore-control create-gateway \
    --name "snowflake-<AGENT>-gateway" \
    --description "Gateway for Snowflake Cortex Agent <AGENT>" \
    --role-arn "<GATEWAY_IAM_ROLE_ARN>" \
    --protocol-type MCP \
    --authorizer-type NONE \
    --authorizer-configuration '{}' \
    --region <AWS_REGION>
```

**Note**: User must provide `<GATEWAY_IAM_ROLE_ARN>` - an IAM role ARN with permissions for AgentCore operations.

**Save the output:**
- `gatewayId` - Gateway identifier
- `gatewayArn` - Gateway ARN

---

### Step 9: Create API Key Credential Provider

Store the PAT token as an API key credential provider:

```bash
aws bedrock-agentcore-control create-api-key-credential-provider \
    --name "snowflake-<AGENT>-pat-provider" \
    --api-key "<PAT_TOKEN_FROM_STEP_6>" \
    --region <AWS_REGION>
```

**Save the output:**
- `credentialProviderArn` - Credential provider ARN

---

### Step 10: Create Gateway Target

Create the MCP target pointing to Snowflake:

```bash
aws bedrock-agentcore-control create-gateway-target \
    --gateway-identifier "<GATEWAY_ID_FROM_STEP_8>" \
    --name "snowflake-<AGENT>-mcp-target" \
    --description "Snowflake MCP Server for <AGENT>" \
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
                "providerArn": "<CREDENTIAL_PROVIDER_ARN_FROM_STEP_9>",
                "credentialParameterName": "Authorization",
                "credentialPrefix": "Bearer ",
                "credentialLocation": "HEADER"
            }
        }
    }]' \
    --region <AWS_REGION>
```

---

### Step 11: Verify Connection

**Verify gateway status:**

```bash
aws bedrock-agentcore-control get-gateway \
    --gateway-identifier "<GATEWAY_ID>" \
    --region <AWS_REGION>
```

**Verify target status:**

```bash
aws bedrock-agentcore-control get-gateway-target \
    --gateway-identifier "<GATEWAY_ID>" \
    --target-id "<TARGET_ID_FROM_STEP_10>" \
    --region <AWS_REGION>
```

**Present completion message:**

```
SETUP COMPLETE
==============

Your Cortex Agent is now accessible via AWS Bedrock AgentCore!

Gateway ID:  <GATEWAY_ID>
Target ID:   <TARGET_ID>
MCP Endpoint: https://<ACCOUNT>.snowflakecomputing.com/api/v2/databases/<DATABASE>/schemas/<SCHEMA>/mcp-servers/<AGENT>_MCP_SERVER

IMPORTANT NOTES
===============

1. PAT Token Expiration: Your token expires in 90 days. Set a reminder to rotate it.
2. Network Policy: Restrict the CIDR in production to AWS IP ranges only.
3. AgentCore Preview: Bedrock AgentCore is in preview. APIs may change.
```

---

## Quick Reference

### Snowflake Objects Created

| Object | Name |
|--------|------|
| MCP Server | `<DATABASE>.<SCHEMA>.<AGENT>_MCP_SERVER` |
| Service User | `<AGENT>_MCP_USER` |
| Role | `<AGENT>_MCP_ROLE` |
| Network Rule | `<AGENT>_AWS_NETWORK_RULE` |
| Network Policy | `<AGENT>_MCP_NETWORK_POLICY` |
| Auth Policy | `<AGENT>_MCP_AUTH_POLICY` |
| PAT Token | `<AGENT>_MCP_PAT` |

### AWS Resources Created

| Resource | Name |
|----------|------|
| Gateway | `snowflake-<AGENT>-gateway` |
| Credential Provider | `snowflake-<AGENT>-pat-provider` |
| Gateway Target | `snowflake-<AGENT>-mcp-target` |

### Key URLs

| URL | Value |
|-----|-------|
| MCP Server Endpoint | `https://<ACCOUNT>.snowflakecomputing.com/api/v2/databases/<DATABASE>/schemas/<SCHEMA>/mcp-servers/<AGENT>_MCP_SERVER` |

---

## Troubleshooting

### PAT Token Generation Fails
- Verify network policy is attached to user: `DESCRIBE USER <AGENT>_MCP_USER;`
- Check authentication policy allows PAT: `DESCRIBE AUTHENTICATION POLICY <AGENT>_MCP_AUTH_POLICY;`

### Gateway Target Status "FAILED"
- Verify PAT token is correct and not expired
- Check MCP server exists: `SHOW MCP SERVERS IN SCHEMA <DATABASE>.<SCHEMA>;`
- Verify credential provider ARN is correct

### "Object does not exist" Error
- Verify grants were applied: `SHOW GRANTS ON MCP SERVER <DATABASE>.<SCHEMA>.<AGENT>_MCP_SERVER;`
- Check role has access: `SHOW GRANTS TO ROLE <AGENT>_MCP_ROLE;`

### Permission Denied
- Verify warehouse access: `SHOW GRANTS ON WAREHOUSE <WAREHOUSE>;`
- Ensure PAT token was generated with correct role restriction

### Token Expired
- Generate new PAT: `ALTER USER <AGENT>_MCP_USER ADD PROGRAMMATIC ACCESS TOKEN ...`
- Update credential provider with new token

---

## Cleanup

To remove the integration:

**AWS Resources:**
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

**Snowflake Resources:**
```sql
-- Remove PAT token
ALTER USER <AGENT>_MCP_USER DROP PROGRAMMATIC ACCESS TOKEN <AGENT>_MCP_PAT;

-- Drop objects
DROP MCP SERVER IF EXISTS <DATABASE>.<SCHEMA>.<AGENT>_MCP_SERVER;
DROP USER IF EXISTS <AGENT>_MCP_USER;
DROP ROLE IF EXISTS <AGENT>_MCP_ROLE;
DROP NETWORK POLICY IF EXISTS <AGENT>_MCP_NETWORK_POLICY;
DROP NETWORK RULE IF EXISTS <AGENT>_AWS_NETWORK_RULE;
DROP AUTHENTICATION POLICY IF EXISTS <AGENT>_MCP_AUTH_POLICY;
```

---

## Stopping Points

- After Step 1: Confirm agent coordinates and AWS region
- After Step 6: Ensure PAT token is saved securely
- After Step 7: Review permissions before granting (security checkpoint)
- After Step 11: Verify end-to-end connectivity

## Output

- Snowflake MCP Server exposing Cortex Agent
- Service user with PAT token for authentication
- AWS AgentCore Gateway with MCP target
- Working connection between AgentCore and Snowflake Agent
