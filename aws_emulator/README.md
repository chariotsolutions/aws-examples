Supporting files for the blog post [Evaluating AWS Emulator]().

## CloudFormation Templates

The blog post mentions the following templates. Since there's no Console for the emulator, I
recommend using [this program](https://github.com/kdgregory/aws-misc/blob/trunk/utils/cf-deploy.py)
to create the stacks (it's written in Python, and requires the `boto3` library).

* [create_role.yml](create_role.yml): creates a role that uses an AWS managed policy.
  [This program](https://github.com/kdgregory/aws-misc/blob/trunk/utils/assume-role.py) will
  let you start a new Linux shell with credentials for that role.

* [httpgw_base.yml](httpgw_base.yml): creates an API Gateway (v2) that supports proxied static
  content and an API endpoint that invokes a Lambda.

* [rds-mysql.yml](rds-mysql.yml): creates a MySQL RDS database and supporting objects. The admin
  user and password for this database are stored in a secret, and the secret ARN is provided in
  the stack's outputs.

  The following command should properly deploy this stack (unless the emulator changes its default
  VPC and Subnet IDs, or supports newer minor versions of MySQL.

  ```
  cf-deploy.py RDS rds-mysql.yml /tmp/stack_config.json \
               VpcId=vpc-00000000000000001  \
               SubnetIds=subnet-00000000000000007,subnet-00000000000000009 \
               MySQLFamilyVersion=8.4 MySQLPatchVersion=4
  ```


## Useful CLI commands

Without the Console, and can be difficult to see the effect of your actions. These are some of
the [CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) commands
that I used while writing this post.

* Describe CloudFormation stack events.

  This is useful when a stack fails to deploy or update.

  ```
  aws cloudformation describe-stack-events --stack-name "STACK_ARN" \
      --output table --query 'StackEvents[].[Timestamp,LogicalResourceId,ResourceStatus,ResourceStatusReason]'
  ```

* Retrieve stack outputs.

  If you use the `cf-deploy.py` tool, the stack's outputs are written to the provided configuration
  file. Otherwise, this is what you need to run.

  ```
  aws cloudformation describe-stacks --stack-name "STACK_ARN" --output table --query 'Stacks[].Outputs[].[OutputKey,OutputValue]'
  ```

* Delete a stack.

  The alternative, if you're just experimenting, is to restart the emulator.

  ```
  aws cloudformation delete-stack --stack-name "STACK_ARN"
  ```


* List subnets.

  You need to run this before deploying the RDS stack, because it requires the VPC ID and
  a comma-separated list of subnets (just pick two from this list).

  ```
  aws ec2 describe-subnets --output table --query 'Subnets[].[VpcId,SubnetId,CidrBlock]'`
  ```

* Identify currently supported RDS engine versions.

  You also need to run this before deploying the RDS stack.

  The emulator only supports a limited number of engine versions (which is strange, given that it's not
  really running a database). If you pick an unsupported version, the stack deploy will fail, so it's
  worth running this beforehand.

  ```
  aws rds describe-db-engine-versions --engine mysql --query 'DBEngineVersions[*].EngineVersion'
  ```

* Retrieve secret value.

  You'll need to get the secret ARN from the stack outputs, or use `aws secretsmanager list-secrets`.

  ```
  aws secretsmanager get-secret-value --secret-id "SECRET_ARN" --query 'SecretString'
  ```

  The output from this command is stringified JSON, and JMESPath (the query language for the CLI)
  doesn't provide a way to parse it. If you have `jq`, then you should use this command instead:

  ```
  aws secretsmanager get-secret-value --secret-id "SECRET_ARN" --query 'SecretString' | jq '.|fromjson'
  ```
