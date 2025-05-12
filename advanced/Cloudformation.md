# Cloudformation: Cloud Application Infrastructure

<br />

All the API's cloud infrastructure is on AWS and should be managed through Cloudformation. In both `prod` and `dev` environments, we use Cloudformation to create, update, or delete the stack. Next, we will see how the implementation process works in a secure and modular manner.

---

<br /><br />

## Contents

**1.** [**Infrastructure Files**](#1-infrastructure-files)  
* 1.1 [File Structure](#11-file-structure)  
* 1.2 [YAML Definitions](#12-yaml-definitions)

**2.** [**AWS CLI Configuration**](#2-aws-cli-configuration)

**3.** [**Cloudformation Commands**](#3-cloudformation-commands)  
* 3.1 [Configuration](#31-configuration)  
* 3.2 [Deploy](#32-deploy)  
* 3.3 [Update](#33-update)  
* 3.4 [Delete](#34-delete)

<br /><br />

## 1. **Infrastructure Files**

### 1.1 File Structure

The YAML infrastructure files are located in `/infrastructure` and organized as follows:

```mermaid
%% A diagram showing the yaml files connection
graph TD
    main["main.yaml"] --> iam["iam.yaml"]
    main --> lambda["lambda.yaml"]
    main --> api_gateway["api-gateway.yaml"]
    main --> ecr["ecr.yaml"]
    main --> rds["rds.yaml"]
    main --> s3["s3.yaml"]
```

Each `yaml` file contains the definitions of its respective infrastructure and is imported by main.yaml during execution. The **import order is important** as some parts depend on references created in other files, which must be processed beforehand.

<br />

### 1.2 YAML Definitions

The YAML files follow the standard outlined in the [Cloudformation documentation](https://docs.aws.amazon.com/cloudformation/), declaring resources, creating policies, defining names and variables, and linking the various parts of the application.

<br />

Notable components defined in the YAML file include:
- **Resources**: Define elements of the infrastructure.
- **Parameters**: User-supplied parameters at execution time.
- **Outputs**: Output values after the creation of resources.
- **Conditions**: Conditional logic for resources based on parameters.

<br /><br />

## 2. **AWS CLI Configuration**

Before you begin, configure the AWS keys using the AWS CLI (`aws-cli` and `sam`):

```bash
aws configure --profile dev
```

Specify the profile you want to configure.

<br />

You will be prompted for:
- **aws_access_key_id**: Your AWS access key ID.
- **aws_secret_access_key**: Your AWS secret access key.
- **region**: AWS region (e.g., us-east-1).

<br />

The configuration is saved in `~/.aws/config` (for region) and `~/.aws/credentials` (for keys).

<br />

Verify the profile settings:

```bash
aws configure list --profile dev
```

<br /><br />

## 3. **Cloudformation Commands**

The YAML files above allow you to create, update, and delete the cloud infrastructure.

<br />

### 3.1 Configuration

Set up the deployment of the main stack by defining the parameters for the `sam-cli` calls for the `api-stack`:

<br />

```bash
sam deploy --stack-name api-stack --template-file ./infrastructure/main/main.yaml --capabilities CAPABILITY_IAM --resolve-image-repos --resolve-s3 --profile dev --guided --no-execute-changeset
```

**Explanation:** 
- The `deploy` command starts the cloud infrastructure deployment.
- The `--stack-name` parameter (here set as **api-stack**) names the stack.
- The `--template-file` parameter specifies the YAML file to execute.
- The `--capabilities` parameter grants the necessary permissions, in this case, `CAPABILITY_IAM`.
- The `--resolve-image-repos` option ensures that image repositories are correctly resolved.
- The `--resolve-s3` option allows the creation of an S3 bucket to store process files.
- The `--profile` parameter selects the AWS profile defined earlier (in this case, `dev`).
- The `--guided` flag initiates a configuration process, outlined below.
- The `--no-execute-changeset` flag prevents actual creation of resources or changes to the stack immediately.

<br />

#### Configuration Process:

Upon running the command above, you will encounter a series of prompts such as:

```bash
Stack Name [api-stack]: 
AWS Region [us-east-1]: 

Parameter ENVIRONMENT [production]: development
...

# Shows the resource changes to be deployed and requires a 'Y' to initiate deployment
Confirm changes before deploy [y/N]: y
# SAM requires permission to create roles to connect to the resources in your template
Allow SAM CLI IAM role creation [Y/n]: y
# Retains the state of previously provisioned resources if an operation fails
Disable rollback [y/N]: n

The resource AWS::Lambda::Function 'ApiLambdaFunction' has a specified ECR registry image for Code. It will not be built and
SAM CLI does not support invoking it locally.

Save arguments to configuration file [Y/n]: y
SAM configuration file [samconfig.toml]:
SAM configuration environment [default]: development
```

Values shown in brackets are the default settings.

<br />

Your configuration should resemble this setup, defining the application environment variables (`Parameter`) based on the values set for the `dev` environment.

<br />

The configuration is stored in `samconfig.toml` for the stack, which is ignored by `.gitignore` as it contains sensitive data.

<br />

**NOTE:** The `--guided` flag sets up the deployment, whereas `--no-execute-changeset` prevents the actual deployment of the resources on AWS. Modify these commands only if you intend to deploy directly, without configuring parameters first.

<br />

### 3.2 Deploy

Now deploy the infrastructure as previously configured. This time, it is not necessary to define execution parameters again.

<br />

The deployment for the `dev` environment is divided into:

#### 3.2.1 RDS

Deploy the Postgres RDS along with a `VPC`, isolated from the rest of the application to protect the database from updates:

```bash
sam deploy --stack-name api-rds-stack --template-file ./infrastructure/rds/main.yaml --config-env dev
```

This command creates the database in an isolated stack named `api-rds-stack`.

<br />

#### 3.2.2 ECR

Deploy the `api-ecr-stack`, which contains the `ECR` repository that will store the images to be executed by the subsequent `Lambda` function:

```bash
sam deploy --stack-name api-ecr-stack --template-file ./infrastructure/ecr/ecr.yaml --config-env dev
```

After this step, commit the changes in `dev` to add an image to the repository, which will later be used by the `Lambda`. Note that the action might fail initially since the corresponding Lambda has not yet been created.

<br />

#### 3.2.3 Main

With both `RDS` and `ECR` in place, deploy the main infrastructure:

```bash
sam deploy --stack-name api-stack --template-file ./infrastructure/main/main.yaml --config-env dev
```

The remainder of the infrastructure will be deployed, including `Lambda`, `ApiGateway`, `S3`, and `IAM`, connecting to the previously created `RDS` and `ECR`.

<br />

### 3.3 Update

To update the `api-stack` when necessary:

```bash
aws cloudformation update-stack --stack-name api-stack --template-body ./infrastructure/main/main.yaml --capabilities CAPABILITY_IAM --profile dev
```

<br />

### 3.4 Delete

If you need to delete the `api-stack` at any point, use the command below:

```bash
aws cloudformation delete-stack --stack-name api-stack --region us-east-1 --profile dev
```

<br />

---

### **References**

- [Cloudformation Documentation](https://docs.aws.amazon.com/cloudformation/)
- [SAM Documentation](https://docs.aws.amazon.com/serverless-application-model/)

<br /><br />
