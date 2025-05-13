# Cloud Infrastructure Deployment

<br />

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

<br />

To deploy the application on the cloud, first we need to deploy the infrastructure on the cloud. For that we will use **Cloudformation** and the **SAM  CLI**. All the infrastructure files can be found on the `/infrastructure` directory on the project root.

---

<br /><br />

## 1. Deployment Workflow

The infrastructure deployment should be done step by step, because one service is deeply bonded with the other.

### 1.1 RDS

Deploy the Postgres RDS along with a `VPC`, isolated from the rest of the application to protect the database from updates:

```bash
sam deploy --stack-name api-rds-stack --template-file ./infrastructure/rds/main.yaml --config-env dev
```

This command creates the database in an isolated stack named `api-rds-stack`.

<br />

### 1.2 ECR

Deploy the `api-ecr-stack`, which contains the `ECR` repository that will store the images to be executed by the subsequent `Lambda` function:

```bash
sam deploy --stack-name api-ecr-stack --template-file ./infrastructure/ecr/ecr.yaml --config-env dev
```

After this step, commit the changes in `dev` to add an image to the repository, which will later be used by the `Lambda`. Note that the action might fail initially since the corresponding Lambda has not yet been created.

<br />

### 1.3 Main Stack

With both `RDS` and `ECR` in place, deploy the main infrastructure:

```bash
sam deploy --stack-name api-stack --template-file ./infrastructure/main/main.yaml --config-env dev
```

The remainder of the infrastructure will be deployed, including `Lambda`, `ApiGateway`, `S3`, and `IAM`, connecting to the previously created `RDS` and `ECR`.


<br />

## 2. Additional Info

If you want to undestand in more detail how this process works, how to modify the Cloudformation files and how to update and delete the stack, check the [Cloudformation](https://github.com/JaquesM/fastapi-template/wiki/cloudformation) documentation.

<br /><br />
