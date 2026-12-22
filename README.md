2-tier flask app is my pet project where its using python flask as a frontend and db as backend .
Using Dockerfile to create python image using a lightweight base where it has used app.py for the python flask application code.
And then a docker compose to deploy both of these services to work together and later in jenkins for automated deployments.


Project Structure -

```text
2-tierflask-app
├── app.py
├── Dockerfile
├── docker-compose.yml
├── Jenkinsfile
├── requirements.txt
└── README.md

## Prerequisites

Before running this project, make sure you have the following tools installed on your machine:

* **Git** (to clone the repository)
* **Docker** (to build and run the containers)
* **Docker Compose** (to orchestrate the Flask app and database together)

### Verify Installation

Run these commands in your terminal to confirm everything is ready:

```bash
git --version
docker --version
docker compose version

