# Continuous Integration

<br />

```mermaid
flowchart TD
    %% GitHub Actions Workflow to update AWS Lambda
    subgraph Github Actions
        trigger["Push to main or dev branch"]
        buildImage["Build, tag, and push image to Amazon ECR"]
        deployLambda["Deploy image to AWS Lambda"]
        pytest["Run Pytest Tests"]
    end

    trigger --> pytest
    pytest --> buildImage
    buildImage --> deployLambda
```

<br />

Once a commit is pushed to the `dev` or `main` branch, the application in the cloud is automatically updated through GitHub Actions and CI/CD.
<br />

The application is hosted on **AWS**, using a custom domain and environment variables. At every commit, the container image running on the cloud is updated. The AWS stack includes Lambda, ECR, and Api Gateway, as well as RDS and all related services. More information can be found in the [Stack](https://github.com/JaquesM/fastapi-template/wiki/stack).
<br />

If you don't have the infrastructure already deployed on AWS, please check the [Cloudformation](https://github.com/JaquesM/fastapi-template/wiki/cloudformation) guide order to instantiate the required services on the cloud. 

---

<br /><br />

## 1. Deployment Workflow

When a modification is made, before it is merged into the `dev` branch, it must be tested locally following the best practices of the [git workflow](https://github.com/JaquesM/fastapi-template/wiki/git-workflow).

<br />

### 1.1 Local Execution

Besides checking that the code functions as expected and running all necessary tests, you need to ensure that the code builds successfully:

```bash
fastapi run
```

Or run it through **Docker** <br />

Fix any initialization errors or warnings that appear during this process.

<br />

### 1.2 Local Testing

Tests must be run locally before the commit is published:

```bash
pytest
```

If any tests fail, an error log will appear at the end of the tests. Resolve these errors before pushing the commit. The system will not accept a deploy unless all tests pass. For more information about testing, checkout the [tests](https://github.com/JaquesM/fastapi-template/wiki/tests) documentation.

<br />

### 1.3 Deployment in the Cloud

Once the previous step is successfully completed, a new commit must be pushed to Github. This will trigger an update of the version of the application running in the respective environment, which can be accessed at:

* Base - https://api.yourdomain.com
* Documentation - https://api.yourdomain.com/docs

<br /><br />

## 2. Deployment Process

Below is an overview of what happens when a commit is made to the `dev` or `main` branches.

<br />

The Continuous Integration (CI) and Continuous Deployment (CD) process is handled through GitHub Actions, following these steps:

<br />

- 1. If a new migration file is found, the database schema will migrate to the newer version available (head).

- 2. The project is tested and must pass all established tests using the Pytest framework.

- 3. If all tests pass, the application container is built and its resulting artifact is uploaded to the ECR. The Lambda is updated with the latest image from ECR, refreshing the application as a whole.

After this process, the new version of the project can be accessed at the URL corresponding to the respective branch.

<br /><br />
