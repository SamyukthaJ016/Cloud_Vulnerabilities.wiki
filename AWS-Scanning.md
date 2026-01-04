# AWS Scanning Logic

## Services Covered
- IAM
- S3
- EC2
- CloudTrail
- Security Groups

## IAM Permissions
The scanner requires read-only permissions for auditing cloud configurations.

## Common Misconfigurations Detected
- Public S3 buckets
- Open security groups
- Over-privileged IAM roles
- Missing logging and monitoring

## Output
All findings are normalized into a common JSON structure for storage and visualization.
