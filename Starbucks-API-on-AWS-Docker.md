Key Tasks Include:

Setting up your AWS Command Line Client (AWS CLI), if you have not already done so
Build Starbucks REST API
Configure a AWS Docker Registry
Configure and Launch a AWS EC2 Container Cluster
Deploy Starbucks REST API
Test Deployment using Postman

Question 1

PART 1 - EC2 CONFIG & LAUNCH - AWS CLI

    https://aws.amazon.com/cli/ (Links to an external site.)Links to an external site. 
    http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html (Links to an external site.)Links to an external site. 
    http://docs.aws.amazon.com/cli/latest/userguide/installing.html (Links to an external site.)Links to an external site. 
   

Install (if needed) AWS CLI and run the following command:
    aws --version

    Sample Output:
    aws-cli/1.11.66 Python/2.7.13 Darwin/16.4.0 botocore/1.5.29


Question 2

PART 1 - EC2 CONFIG & LAUNCH - BUILD STARBUCKS API

Using the Starbucks Version 3 Sample Code:
https://github.com/paulnguyen/cmpe281/tree/master/restlet/starbucks_v3
Build the Java Project JAR and Test a Local Run of the App using CURL

 
Question 3

PART 1 - EC2 CONFIG & LAUNCH - DEPLOY CONTAINERS (Using First Run Wizard)

http://docs.aws.amazon.com/AmazonECS/latest/developerguide/ECS_GetStarted.html (Links to an external site.)Links to an external site.
https://us-west-1.console.aws.amazon.com/ecs/home?region=us-west-1#/firstRun (Links to an external site.)Links to an external site.  
      

Step 1:  Click the "Get Started" Button - Make sure both options on Wizard is  Selected then Click "Continue" and Proceed.

[x] Deploy a sample application onto an Amazon ECS Cluster

[x] Store container images securely with Amazon ECR

Step 2:   Select Repository Name: cmpe281

Sample URI: 060340690398.dkr.ecr.us-west-1.amazonaws.com/cmpe281

Step 3:   Build, Tag and Push Docker Image

Retrieve the docker login command that you can use to authenticate your Docker client to your registry:
aws ecr get-login --region us-west-1
Run the docker login command that was returned in the previous step.

Build your Docker image using the following command. You can skip this step if your image is already built:
docker build -t cmpe281 .
After the build completes, tag your image so you can push the image to this repository:  (Note - Use your Repository)
docker tag cmpe281:latest 060340690398.dkr.ecr.us-west-1.amazonaws.com/cmpe281:latest
Run the following command to push this image to your newly created AWS repository (Note - Use your Repository):
docker push 060340690398.dkr.ecr.us-west-1.amazonaws.com/cmpe281:latest
Step 4:  Create a task definition  (Note - Use your Repository and Image)

Task Definition Name:      starbucks-api
Container Name:            starbucks-api
Image:                     060340690398.dkr.ecr.us-west-1.amazonaws.com/cmpe281:latest
Memory Limits (Hard):      300 (MBs)
Port Mappings:    
    Host Port               9090    
    Container Port          9090    
    Protocol                TCP
Step 5:  Configure Service

Service Name:                  starbucks-api
Desired number of tasks:       2
Container name (host port):    starbucks-api:9090
ELB listener protocol:         http
ELB listener port:             9090
ELB health check:              http:9090/
Service IAM role:              ecsServiceRole
    ◦                
Step 6:  Configure Cluster

Cluster Name:                 starbucks-api
EC2 instance type:            t2.micro
Number of instances:          2
Key Pair:                     cmpe281-us-west-1
Security Group:               Allowed ingress source: Select "Anywhere"
Container instance IAM role: Create New Role (ecsServiceRole)
Step 7:  Once the Deployment is Completed, Upload a PDF Printout or Full Screenshot showing Completion Success (for example):


aws-ec2-containers-example-deployed.png

 Lab5Amazon EC2 Container Service.pdf
 
Question 4

PART 1 - EC2 CONFIG & LAUNCH - EC2 Instances


 
Question 5

PART 1 - EC2 CONFIG & LAUNCH - EC2 Container Instances

In your EC2 Container Cluster's ECS Instances Sub-Tab
Take a screenshot and upload showing the ECS instances in your Container Cluster

 
Question 6

PART 1 - Ping Starbucks Service Running in AWS Containers

Using Postman or Curl, send a "Ping API Call" to REST API
Upload a screenshot of your Request and Response.  Include the Request/Response Body
Note:  If using Postman, show the "Postman Console" to capture and API call
 Lab5Q6.png
 
Question 7

PART 1 - Place Starbucks Order Sequence

Using Postman or Curl, send the following sequence of API calls to your EC2 Container REST Service:
Place a New Starbucks Order
Get Starbucks Orders (Note: get a list of orders)
Get Starbucks Orders (Note: same call as in #2)
Upload a screenshot of showing the requests and responses (including request/response body)
for each of the three API Calls.  use a PDF document to include multiple images if necessary.

 
Question 8

PART 2 - Analysis of Results & Fixes 

Based on your API Test Results (from question above). 
Explain what the Problem is with the API Responses.
What can be done to fix this problem?
Fix the Problem and Upload Evidence of the fix you made. 

Include multiple Screenshots proving the fix along with your analysis and explaination of the solution.
Screenshots can include:
AWS Configurations you made
REST API Test Results (using Postman or Curl)
Any Source Code Changes to Restlet API Code
 Lab5Q8.pages
