# MCP Overview

## What is MCP in this Project?
MCP (Model Context Protocol) acts as the orchestration layer that manages cloud scanning tools, routes requests, and normalizes outputs.

## MCP Responsibilities
- Tool registration
- Request routing
- Scan execution control
- Standardized output handling

## MCP Tools Used

| Tool Name | Purpose | Input | Output |
|---------|--------|-------|--------|
| aws_mcp_server | AWS resource scanning | Account, Region | Findings JSON |
| cloudfox_runner | IAM attack path analysis | AWS Profile | Permissions Graph |
| scheduler | Periodic scan execution | Schedule config | Scan triggers |

## Tool Templates
Each tool follows a standardized MCP template:
- Input schema
- Execution logic
- Output normalization
