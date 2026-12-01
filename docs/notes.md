# Deployment Notes

## Environment
- Platform: iximiuz Labs temporary Ubuntu playground
- Operating System: Ubuntu 26.04
- Git: 2.53.0
- Docker: 29.1.3
- Application: Flask Expense Tracker
- Port: 5000

## Deployment Steps
1. Updated package lists.
2. Installed Docker.
3. Started Docker service manually.
4. Cloned the GitHub repository.
5. Built the Docker image.
6. Started the container with port 5000 mapped.
7. Exposed port 5000 through iximiuz Labs and set access to Public.
8. Opened the application using the public URL.

## Challenges and Solutions
- Docker was not preinstalled: installed it using `sudo apt install -y docker.io`.
- Docker service did not start automatically: started it using `sudo service docker start`.
- Playground initially exposed port 5000 as Private: changed the access setting to Public.
- The playground is temporary, so the public URL is available only while the playground remains active.

## Verification
- `sudo docker ps` showed the container running.
- `curl http://localhost:5000` returned the Expense Tracker HTML page.
- The public browser URL opened the Expense Tracker application.

## Status
Application deployed and tested successfully on the temporary iximiuz Labs playground.
