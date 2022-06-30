# General System Architecture
![image](https://user-images.githubusercontent.com/37344488/176765770-c919c6c1-8738-452e-ab2b-754759c0bcf9.png)

The user's device (through the iOS App at this [GitHub Repo](https://github.com/MarinaFX/Fiero/wiki)) will send requests to the API present at this current GitHub Repo. The API will be waiting for the requests while running in an AWS's EC2. We are using Docker to set the environment at the EC2, with one container for the Node.js API and other container for our PostgresSQL database (will use a volume inside the EC2, but outside the Docker's container).

# API Architecture
![image](https://user-images.githubusercontent.com/37344488/176773221-9d7fce6e-1cb5-4744-895f-4fd72b5c09a1.png)
The API has 5 layers, each one has its own responsibilities and communicates with at least one other layer.<br/>
Routes: Waits for requests at an specific URL path;<br/>
Controller: Check if the requests came with valid parameters and if its all ok, pass the call to the service layer;<br/>
Service: Processes the data received by controller to give the correct response to the client;<br/>
Repository: Makes connection and queries to our Postgres database when service layer asks for it;<br/>
Model: Describes our objects, to connect database and code.