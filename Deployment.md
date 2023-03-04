In this project we have a custom deployment pipeline which runs on GitHub Actions. This pipeline automatically builds the application, dockerizes it, and deploys it to google cloud run. This pipeline will run on merged PRs or direct pushes to main.


In this project we have two custom deployment pipelines. The first pipeline "Build and Deploy to Cloud Run" automates the build and deployment of a containerised application to Google Cloud Run. The pipeline is triggered when a push event is made to the "main" branch. It performs the following tasks:

1. Authenticates with Google Cloud using a credentials JSON file.
2. Builds the application Docker image, adding env vars as build arguments, and pushes the image to Google Cloud Artifact Registry.
3. Deploys the container image to Cloud Run as a new revision of the "hiring-registration-system" service, using the container image from the previous step.

The second pipeline "Bump a new software version" automates the process of incrementing the application version number, tagging the git commit. This is useful for calculating devops performance metrics.

The Deployments can be visualised as the following diagram:
![](https://raw.githubusercontent.com/2023Seng371Team7/Hiring-Registration-System/main/assets/CI%20CD%20Diagram.drawio.png) 

The deployment can be viewed and tested here:   
Prod: [https://hiring-registration-system-prod-tbomrea3iq-uw.a.run.app/](https://hiring-registration-system-prod-tbomrea3iq-uw.a.run.app/)  
Staging: [https://hiring-registration-system-stage-tbomrea3iq-uw.a.run.app/](https://hiring-registration-system-stage-tbomrea3iq-uw.a.run.app/)

Therefore tools we've used for the CI/CD pipeline:
* GitHub Actions
* Docker (images that are deployed)
* GCP (Google Cloud Platform)
* Django Testing Framework and Faker (for fake data for tests)

Reasons we chose specific tools over others:
* GitHub Actions : Because it was easier to configure and setup than Jenkins as our project was already in Github (we didn't have to give access keys for the project since GitHub had access to it)
* Docker: Our team had already previous experience with Docker so it was easier to setup and get started than using alternatives like Podman
* GCP : We didn't have our own server and our team already had an account in GCP so this was a good option for us.
