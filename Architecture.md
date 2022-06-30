# General System Architecture
![image](https://user-images.githubusercontent.com/37344488/176765770-c919c6c1-8738-452e-ab2b-754759c0bcf9.png)

The user's device (through the iOS App at this [GitHub Repo](https://github.com/MarinaFX/Fiero/wiki)) will send requests to the API present at this current GitHub Repo. The API will be waiting for the requests while running in an AWS's EC2. We are using Docker to set the environment at the EC2, with one container for the Node.js API and other container for our PostgresSQL database (will use a volume inside the EC2, but outside the Docker's container).