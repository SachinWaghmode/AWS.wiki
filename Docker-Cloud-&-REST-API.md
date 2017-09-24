Introduction:
In this Lab, you will be working with a sample implementation of the Restbucks API implemented in Java with Restlet.  You will test the API locally with Postman, Deploy and test using a Local Docker Host, and finally deploy to Docker Cloud.
Key Steps:
•	Install Docker Toolbox or Native Docker
•	Setup Docker Cloud with your AWS Account
•	Install Postman REST API Testing Tool
•	Build the Restbucks API Project (will need Gradle)
•	Test/Deploy Restbucks
Top of Form
 
Flag this Question
PART I - Setup
•	Install Docker Toolbox: 
o	https://www.docker.com/products/docker-toolbox (Links to an external site.)Links to an external site.
o	https://www.docker.com/docker-mac (Links to an external site.)Links to an external site.
o	https://www.docker.com/docker-windows (Links to an external site.)Links to an external site.
o	https://www.docker.com/docker-ubuntu (Links to an external site.)Links to an external site.
o	NOTE:  This lab works best on Mac or Linux.  

If you are using a Windows Machine, it is best to use 
the Docker Toolbox Option to run Docker in a Linux VM.
•	Register for Docker Hub and Docker Cloud Accounts:
o	https://hub.docker.com/ (Links to an external site.)Links to an external site.
o	https://cloud.docker.com (Links to an external site.)Links to an external site.
•	Link Docker Cloud to your AWS Account:
o	https://docs.docker.com/docker-cloud/getting-started/ (Links to an external site.)Links to an external site.
o	Notes: Micro Free-Tier Instance in any AZ
•	Download and Install Postman Desktop App:
o	https://www.getpostman.com/ (Links to an external site.)Links to an external site.
 
Flag this Question
PART II - LOCAL HOST
SOURCE:  https://github.com/paulnguyen/cmpe281/tree/master/restlet/starbucks_v1 (Links to an external site.)Links to an external site.
Compile, Build JAR and Run Local Instance on port 9090 using Makefile Targets:
compile:
    gradle build

jar: compile
    gradle shadowJar

run: 
    echo Starting Service at:  http://localhost:9090
    java -cp build/libs/starbucks-all.jar api.StarbucksServer
 
 
Flag this Question
Question 1
Using Postman's Starbucks Test Collection, run the "Post Starbucks API | Localhost" Test with Postman Console View Enable.
Expand the Request and Response Headers and Bodies, take a Screenshot, and upload here:
Upload 

 
Flag this Question
PART III - LOCAL DOCKER
SOURCE:  https://github.com/paulnguyen/cmpe281/tree/master/restlet/starbucks_v1 (Links to an external site.)Links to an external site.
Compile, Build JAR and Run Local Docker Instance on port 9090 using Makefile Targets:
 docker-build: 
    docker build -t starbucks .
    docker images

docker-run:
    docker run --name starbucks -td starbucks
    docker ps

docker-run-host:
    docker run --name starbucks -td --net=host starbucks
    docker ps
 
Flag this Question
Question 2
Using Postman's Starbucks Test Collection, run the "Post Starbucks API | Docker Local" Test with Postman Console View Enable.
Expand the Request and Response Headers and Bodies, take a Screenshot, and upload here:
 
Flag this Question
PART IV -  DOCKER CLOUD
SOURCE:  https://github.com/paulnguyen/cmpe281/tree/master/restlet/starbucks_v1 (Links to an external site.)Links to an external site.
Using the docker.sh script, build and push a release to Docker Hub and then Deploy to Docker Cloud.
Note: When deploying to Docker Cloud, map the Container's Exported Port 9090 to Docker Cloud's Port 90.
 
Flag this Question
Question 3
Using Postman's Starbucks Test Collection, run the "Post Starbucks API |Docker Cloud (Host IP)" Test with Postman Console View Enable.  You will need to update the Docker Host IP to use your setup.
Expand the Request and Response Headers and Bodies, take a Screenshot, and upload here:

 
Flag this Question
Question 4
In your Docker Cloud Environment, go to the Logs Section and submit a screenshot of the Log Output after running the above Postman Test.
Upload 
Bottom of Form

