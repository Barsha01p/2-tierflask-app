2-tier flask app is my pet project where its using python flask as a frontend and db as backend .
Using Dockerfile to create python image using a lightweight base where it has used app.py for the python flask application code.
And then a docker compose to deploy both of these services to work together and later in jenkins for automated deployments.


Project Structure -

```text
2-tierflask-app
├── app.py
├── Dockerfile
├── requirements.txt
├── docker-compose.yml
├── Jenkinsfile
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

- Create the Python application and dependency files in the project root directory. These files will be packaged inside the Docker image during     the build process.
- Once the application code is ready, we use a `Dockerfile` to package the Flask app into a lightweight image and `docker-compose.yml` to pull      the database image and run both services in separate, connected containers.
- Run the following commands to  build the Flask image, pull the latest MySQL image, and launch both containers in the background.
    
    ```bash
    docker-compose up -d ---> creates the containers 
    docker ps ---> check if both the container are created and running fine
    ```
