Supporting files for the blog post [Evaluating AWS Emulator]().

## Useful CLI commands

aws sts get-caller-identity

aws cloudformation describe-stack-events --stack-name "STACK_ARN"

aws cloudformation delete-stack --stack-name "STACK_ARN"

aws ec2 describe-vpcs

aws ec2 describe-subnets > /tmp/$$

aws rds describe-db-engine-versions --engine mysql --query 'DBEngineVersions[*].EngineVersion'

aws secretsmanager list-secrets

aws secretsmanager get-secret-value --secret-id ""
