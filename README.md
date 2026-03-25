# literate-pancake
Cloud Engineer Intern Coding Challenge - A containerized website run over HTTPS

## Instructions for local testing
run the following commands:
- chmod +x generate-certs.sh
- ./generate-certs.sh

Building the container:
- sudo docker-compose up -d --build

To open locally go to web browser and type in:
https://localhost:8443 or http://localhost:8080
- Since it is running locally ignore the warning, click advanced and then proceed

To view the logs:
sudo docker-compose logs -f web

## Design Choices
Nginx: Nginx is what I have learned to use when building cloud services and is widely seen as
the industry standard.

Cert. Generation: Wrote a bash script, generate-certs.sh, with subjectAltName extensions. This mounts the certs
into the container at runtime using a Docker volume, simulating a much safer pattern.

Port Mapping: Made sure to map 8080 to 8443, so that if the machine is running anything else on the standard
ports there will not be a problem.

## AI Prompts
Tools used: Gemini
Prompts:
- My Nginx container is automatically redirecting me to the wrong port. What Docker or Nginx commands can I
run to see exactly where the traffic is getting lost?
- What is the format to create my Dockerfile and docker-compose.yml files, show me and example.
- I am building a containerized Nginx web server using Docker. I also wrote a bash script that
generates self signed SSL certificates into a local ssl/ directory. Generate a .gitignore file for this
specific project.
- Write a bash script to generate a self signed SSL certificate for local dev. It should create an ssl/
directory and output cert.pem and key.pem into it. It needs to be valid for 365 days, use an RSA 2048
bit key, have no passphrase, and include a subjectAltName extension for both DNS:localhost and IP:127.0.0.1.
- html formatting


## What Would be Improved with Time
Endpoint Checks: Would check on the endpoints by adding a /checkz endpoint and configure docker with checks at
the endpoints to make sure that the container is routing the traffic properly.

CD Pipeline: Add a GitHub Actions to automatically lint the Dockerfile and build the image on every commit.


## Deployment to cloud provider
This is what deployment to AWS would look like
Registry: Push the built Docker image to Amazon ECR.
Compute: Create an Amazon ECS cluster using AWS Fargate to run the container in a serverless, scalable way.
Networking and Security: Deploy an Application Load Balancer in a public subnet to receive internet traffic.
- Use AWS Certificate Manager to get public SSL certificate and attach it to the ALB.
- The ALB would handle SSL termination and forward traffic to the Fargate containers over HTTP within the
secure, private VPC, making local self-signed certificates unnecessary.


## Why storing a private SSL key in a repository would be a bad practice
Problem 1: Anyone with read access to the code can download the key, impersonate the server, or
decrypt intercepted traffic.
Problem 2: Even if deleted in a future commit, the key remains in the Git history forever unless the
repo is completely scrubbed.
Solution: Secrets should always be injected at runtime using secrets management tools provided by places like
AWS.
