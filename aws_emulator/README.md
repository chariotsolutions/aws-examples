Supporting files for the blog post [Trying out the AWS Emulator](https://chariotsolutions.com/blog/post/trying-out-the-aws-emulator/).

## CloudFormation Templates

The blog post mentions the following templates. Since there's no Console for the emulator, I
use [this program](https://github.com/kdgregory/aws-misc/blob/trunk/utils/cf-deploy.py) to
create the stacks. It's written in Python, and requires the `boto3` library. If you're not
familiar with `pip` and/or virtual environments, you can use the CLI; see below for an
example.

* [create_role.yml](create_role.yml): creates a role that uses an AWS managed policy.
  [This program](https://github.com/kdgregory/aws-misc/blob/trunk/utils/assume-role.py) will
  let you start a new Linux shell with credentials for that role.

  ```
  cf-deploy.py RoleExample create_role.yml /tmp/stack_config.json
  ```

* [httpgw_base.yml](httpgw_base.yml): creates an API Gateway (v2) that supports proxied static
  content and an API endpoint that invokes a Lambda.

  ```
  cf-deploy.py APIGatewayExample httpgw_base.yml /tmp/stack_config.json
  ```

  The default configuration for this stack uses GitHub for static content. If you want to use a
  different endpoint, add `StaticContentSource=https://myhost.com` to the end of this command (but
  note that as-of this writing, there's [an issue](https://github.com/aws/aws-emulator/issues/794)
  with how the emulator processes HTTP_PROXY integrations).

* [rds-mysql.yml](rds-mysql.yml): creates a MySQL RDS database and supporting objects. The admin
  user and password for this database are stored in a secret, and the secret ARN is provided in
  the stack's outputs.

  The following command should properly deploy this stack (unless the emulator changes its default
  VPC and Subnet IDs, or removes support for this version of MySQL.

  ```
  cf-deploy.py RDSExample rds-mysql.yml /tmp/stack_config.json \
               VpcId=vpc-00000000000000001  \
               SubnetIds=subnet-00000000000000007,subnet-00000000000000009 \
               MySQLFamilyVersion=8.4 MySQLPatchVersion=4
  ```


## Useful CLI commands

Without the Console, it can be difficult to see the effect of your actions. These are some of the
[CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) commands
that I used while writing this post.

* List all roles.

  ```
  aws iam list-roles --output table --query 'Roles[].[RoleName,Arn]'
  ```  

* Create a stack.

  If you don't want to use the `cf-deploy` tool, you can use the CLI. You'll need to explicitly
  pass each parameter (I've used the RDS example here, since it has the most). And beware that
  this command returns before the stack is actually built (more of an issue with real-world
  deployments, since the emulator is so fast).

  To start, create a parameters file, here named `/tmp/params.json` (you can also specify
  parameters on the command line, but essentially have to replicate this structure as a
  comma-separated list; the example would have been too big to fit on one line).

  ```
  [
    {
      "ParameterKey": "VpcId",
      "ParameterValue": "vpc-00000000000000001"
    },
    {
      "ParameterKey": "SubnetIds",
      "ParameterValue": "subnet-00000000000000007,subnet-00000000000000009"
    },
    {
      "ParameterKey": "MySQLFamilyVersion",
      "ParameterValue": "8.4"
    },
    {
      "ParameterKey": "MySQLPatchVersion",
      "ParameterValue": "4"
    },
  ]
  ```

  Then, pass this file as well as the name of the template file to the `create-stack` command
  (note that `file://rds-mysql.yml` is a pathname relative to the current working directory,
  while `file:///tmp/params.json` is an absolute pathname):

  ```
  aws cloudformation create-stack --stack-name RDSExample \
                                  --template-body file://rds-mysql.yml \
                                  --parameters file:///tmp/params.json \
                                  --capabilities CAPABILITY_NAMED_IAM
  ```

  The output from this command includes the stack ARN, which is required for subsequent operations.


* List all of your stacks

  In case you forgot the ARN of the stack you're working on, or are building several at
  the same time.

  ```
  aws cloudformation describe-stacks --output table --query 'Stacks[].[StackName,StackId]'
  ```

* Describe CloudFormation stack events.

  This is useful when a stack fails to deploy or update, but you can also use it to watch
  youd stack build (although the emulator builds most stacks within a few seconds).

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

  The RDS template requires the VPC ID and a a comma-separated list of subnet IDs. While
  the emulator ships with a default VPC and set of subnets (just pick two from that list),
  you'd need to use this in the real world.

  ```
  aws ec2 describe-subnets --output table --query 'Subnets[].[VpcId,SubnetId,CidrBlock]'`
  ```

* Identify currently supported RDS engine versions.

  You should run this before deploying the RDS stack, to verify that you're using a supported
  engine version.

  The emulator supports a limited number of engine versions (which is strange, given that it's
  emulating the chosen database engine), and if you pick an unsupported version the stack fails
  to deploy.

  ```
  aws rds describe-db-engine-versions --engine mysql --query 'DBEngineVersions[*].EngineVersion'
  ```

* Retrieve secret value.

  The RDS stack uses a generated password, so you'll need to retrieve that from Secrets Manager.
  You can get the secret ARN from the stack outputs, or use `aws secretsmanager list-secrets`.

  ```
  aws secretsmanager get-secret-value --secret-id "SECRET_ARN" --query 'SecretString'
  ```

  The output from this command is stringified JSON, and JMESPath (the query language for the CLI)
  doesn't provide a way to parse it. If you have `jq`, then you should use this command instead:

  ```
  aws secretsmanager get-secret-value --secret-id "SECRET_ARN" | jq '.SecretString|fromjson'
  ```

* Read CloudWatch Logs

  Before you can read logs, you need to identify the log group and log stream of interest:

  ```
  aws logs describe-log-groups --output table --query 'logGroups[].[logGroupName,logGroupArn]'
  ```

  ```
  aws logs describe-log-streams --log-group-name 'GROUP_NAME' \
                                --output table --order-by LastEventTime --descending \
                                --query 'logStreams[].[logStreamName,lastEventTimestamp]'
  ```

  Then you can use the group and stream names to retrieve its events. In most cases, you'll
  want the first log stream in the list, since it has the newest events.

  ```
  aws logs get-log-events --log-group-name 'GROUP_NAME' --log-stream-name 'STREAM_NAME' \
                          --output table --query 'events[].[timestamp,message]'
  ```

  The returned events are padded with spaces, and each log message will probably take more
  than one line on your screen. Pipe the output to `sed -e 's/ *|$//'` to remove excess
  padding.
