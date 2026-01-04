# CloudFox Integration

## Why CloudFox?
CloudFox is used to detect IAM attack paths that are difficult to identify using basic API checks.

## What CloudFox Scans
- IAM permissions
- Trust relationships
- Privilege escalation paths
- Lateral movement possibilities

## Execution Method
CloudFox is executed via subprocess calls from the backend, and outputs results in JSON format.

## Integration Flow
1. MCP triggers CloudFox
2. CloudFox performs analysis
3. Results are parsed and stored
