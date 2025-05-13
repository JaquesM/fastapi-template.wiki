# AWS Lambda Integration for FastAPI Projects

<br />

This page explains how the integration of AWS Lambda with our FastAPI project allows us to create serverless applications. The Lambda, defined in CloudFormation, runs a Docker image stored in ECR and is connected to API Gateway for handling HTTP events. Mangum is used to make the FastAPI app Lambda-compatible, ensuring smooth communication between API Gateway and the FastAPI application.

---

<br /><br />

## Contents

**1.** [**Overview**](#1-overview)

**2.** [**Architecture**](#2-architecture)

**3.** [**Event Handling & Mangum**](#3-event-handling--mangum)

**4.** [**Deployment Configuration**](#4-deployment-configuration)

**5.** [**Best Practices**](#5-best-practices)

**6.** [**Troubleshooting**](#6-troubleshooting)

<br /><br />

## 1. **Overview**

AWS Lambda provides a serverless compute service to run your FastAPI application without managing servers. By deploying your FastAPI app as a Docker image from ECR, you benefit from containerization along with the scalability of Lambda. API Gateway handles incoming HTTP requests which Lambda processes using the Mangum adapter.

<br /><br />

## 2. **Architecture**

The integration leverages several AWS services:
- **AWS Lambda:** Hosts the FastAPI application by running a Docker image.
- **Amazon ECR:** Stores the Docker image containing the FastAPI project.
- **API Gateway:** Routes HTTP requests to the Lambda function, ensuring seamless event triggering.
- **CloudFormation:** Defines and instantiates Lambda resources, networking, and permissions automatically.

<br /><br />

## 3. **Event Handling & Mangum**

Mangum acts as an adapter, converting API Gateway events into ASGI requests recognized by FastAPI. When an event is received:
- API Gateway forwards the HTTP event to AWS Lambda.
- Mangum interprets the event, creating a compatible request for FastAPI.
- FastAPI processes the request and returns a response, which Mangum then formats into a valid API Gateway response.

Example code snippet using Mangum:

```python
from fastapi import FastAPI
from mangum import Mangum

app = FastAPI()

@app.get("/")
async def read_root():
    return {"message": "Hello from Lambda!"}

handler = Mangum(app)
```

<br /><br />

## 4. **Deployment Configuration**

### CloudFormation Setup

The Lambda function is instantiated via CloudFormation with the following considerations:
- The Lambda is based on a Docker image from ECR. Specify the image URI in the CloudFormation template.
- Configure the necessary IAM roles and permissions.
- Link the Lambda to API Gateway endpoints to handle incoming HTTP requests.

Key configuration in the CloudFormation template should include:
- Image URI pointing to the FastAPI Docker image.
- Environment variables (if any) required by the application.
- Necessary VPC settings if the Lambda accesses private resources.

<br /><br />

## 5. **Best Practices**

- **Monitor and Log:** Use AWS CloudWatch to monitor Lambda performance and log errors.
- **Security:** Apply the principle of least privilege for IAM roles associated with the Lambda function.
- **Testing:** Deploy changes to a staging environment using CloudFormation before updating production.
- **Image Optimization:** Keep Docker images lightweight to improve cold start times.
- **Review Mangum Configurations:** Ensure that Mangum properly maps API Gateway events, especially when using custom authorizers or advanced API Gateway features.

<br /><br />

## 6. **Troubleshooting**

If issues arise during operation:
- Check CloudWatch logs for Lambda function errors.
- Ensure the API Gateway configuration correctly maps requests to the Lambda function.
- Verify the Docker image is correctly built and accessible from ECR.
- Test Mangum integration locally to simulate API Gateway events.

<br /><br />

--- 

### **References**

- [AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/)
- [Amazon ECR Documentation](https://docs.aws.amazon.com/AmazonECR/)
- [Mangum GitHub Repository](https://github.com/jordaneremieff/mangum)
- [AWS API Gateway Documentation](https://docs.aws.amazon.com/apigateway/)

<br /><br />
