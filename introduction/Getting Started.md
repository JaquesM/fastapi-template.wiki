# Quick Guide

<br /><br />

Below is a step-by-step guide on how to run the code on your system, along with key highlights about the application. Note that this summary is not enough to fully understand the code; it serves only as an overview. Before running the algorithm on your machine, it is highly recommended that you read all the documentation and gain a solid understanding of the subject.

---

<br /><br />

## 1. Overview

Welcome to the FastAPI Template Wiki, a comprehensive and easy-to-follow guide designed with best practices and organization in mind. While the documentation covers everything from setup to advanced usage, experienced developers might find some sections a bit tedious — for that, I apologize.
<br />

I hope you enjoy exploring this project and its wiki. My aim is to provide a great experience, and I am always available to answer your questions and offer help whenever needed.

<br /><br />

## 2. Getting Started

### 2.1 Installing Dependencies

The package manager used is **uv**:

```bash
uv sync
```

Wait a few moments while the packages are installed. The installed packages can be found in `uv.lock` and will be saved in the `.venv` environment, which is ignored in the `.gitignore` file.

<br />

### 2.2 Activating the Virtual Environment

To activate the environment on Linux:

```bash
source .venv/bin/activate
```

<br />

To activate the environment on Windows:

```bash
.\.venv\Scripts\activate
```

<br />

### 2.3 Setting the Environment Variables

To start, rename the `.env.example` file to `.env` and set the variables acording to your project specifications and infrastructure.

<br />

Only the database variables are really required to start testing the application. If you would like to instantiate an RDS on AWS using the cloudformation files provided in this project, follow [this guide](https://github.com/JaquesM/fastapi-template/wiki/deploy).

<br />

### 2.4 Running the Application

After installing the necessary packages and activating the virtual environment, run the following command to start the application:

```bash
fastapi run
```

<br />

To test the application, open your browser and check the documentation for one of the APIs at `localhost:8000`. You can find the API documentation at `http://localhost:8000/docs`, with the other documentation formats at `/swagger` (Swagger UI) and `/redoc` (Redoc UI), which are FastAPI native docs format.

<br />

### 2.5 Notes

When testing the API locally, please note the following:

* To access protected endpoints, you must authenticate with the API. This should be done through the Email provider by inputting the token received via email to ensure authorization.

* For some endpoints requiring complex argument types such as lists or objects, you may need to use tools like Postman.

* To send emails, the application uses AWS SES by default. If there is no AWS profile configured locally on your machine, or if the profile has not access to SES, you won't be able to send emails. For more information about how to set the AWS profile check [here](https://github.com/JaquesM/fastapi-template/wiki/cloudformation#2-aws-cli-configuration) and the email documentation can be found [here](https://github.com/JaquesM/fastapi-template/wiki/email).

<br />

### 2.6 Running via Docker

It is also possible to run the application locally using Docker:

```bash
docker build . --name api

docker run api
```

Through the `Dockerfile.override` file, the application can be containerized in a manner very similar to the production setup defined in the `Dockerfile`. Note that the original Dockerfile cannot be run locally due to the reasons explained in the [Docker usage documentation](https://github.com/JaquesM/fastapi-template/wiki/docker). You may test the application in your browser as described above.

<br /><br />

## 3. Next Steps

Now that you have the API running on your machine, see the following:

* [How to Deploy de Cloud Infrastructure](https://github.com/JaquesM/fastapi-template/wiki/deploy)
* [How to Add a New Endpoint](https://github.com/JaquesM/fastapi-template/wiki/add-endpoint)
* [How to Manage Migrations like a Pro](https://github.com/JaquesM/fastapi-template/wiki/alembic)

<br />

For more details about the code and its structure, please refer to the full documentation.

<br /><br />
