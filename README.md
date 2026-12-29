# CloudFormation Templates

This repository contains AWS CloudFormation templates written in YAML for creating and configuring cloud infrastructure.

## Components covered

The templates are organized around these AWS services and infrastructure areas:

- EC2
- VPC
- Lambda
- IAM
- S3
- Spark

CloudFormation lets you describe AWS resources as code and deploy them as stacks. Review each template before deploying it, especially when it creates network resources, compute instances, or IAM permissions.

## Prerequisites

- An AWS account
- AWS credentials configured for the account where you plan to deploy
- The AWS CLI, if you want to validate or deploy templates from the command line

To validate a template with the AWS CLI:

```bash
aws cloudformation validate-template --template-body file://path/to/template.yaml
```

To deploy one as a stack:

```bash
aws cloudformation deploy \
  --template-file path/to/template.yaml \
  --stack-name my-stack
```

Replace the example path and stack name with values for the template you are deploying. Some templates may require parameters or additional configuration; check the template before deploying.

## License

This project is licensed under the MIT License. See [LICENSE.md](LICENSE.md) for details.
