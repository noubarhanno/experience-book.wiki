# AWS Hands on experience topics

***

## AWS ECS Deployment and CICD over github actions
In this seciton i will explain how to deploy a docker image of any application no matter what is the platform or the tech stack you use into AWS ECS (Elastic Container Service)

in order to understand the lifecycle we need to list down the resources that we're going to interact with
* ECS (Cluster)
* ECS (Cluster -> Service)
* ECS Task Definition
* ECR (Elastic Container Registry)
* EC2 (Security Group)
* EC2 (Target Group)
* EC2 (Application Load Balancer)
* VPC (Virtual Private Cloud)
* Certificate Manager (ACM)
* DNS Management System (in my case was Cloudflare)
* Github Actions
* Docker

in my example below i will explain how to deploy a docker machine of fastapi application

### Preparing the docker image
first of all we need to prepare the docker image by creating a file name it `Dockerfile` in the root level of our project
<img width="406" alt="Screenshot 2024-01-06 at 10 41 35 AM" src="https://github.com/noubarhanno/experience-book/assets/42891844/f9e847e9-6c8c-4c68-bfae-42f977107c4a">

and add this steps to the docker image in order to manage the steps to build your application once you run `docker build` command

```docker
FROM python:3.11

# 
WORKDIR /code

# 
COPY ./apps/requirements.txt /code/apps/requirements.txt

# 
RUN pip install --no-cache-dir --upgrade -r /code/apps/requirements.txt

# 
COPY ./apps /code/apps
COPY ./social-media.db /code/social-media.db

#
EXPOSE 8000

# 
CMD ["uvicorn", "apps.SocialMedia.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

the steps above has been taken from the official documentation of fastapi [FastAPI in Docker Container ](https://fastapi.tiangolo.com/deployment/docker/#dockerfile)

and here there are some tricky steps like why we're copying the `requirements.txt` first instead of copying all the files first and execute you can find the answers from the official documentation of fastapi in the link mentioned above

**Note: it is important to mention that exposing the port 8000 is important or whatever the port you used in your app**

once the docker image is created the context is copied we can move to the next step

***

### Create ECR Repository
* navigate to AWS console management system and search for ECR (Elastic Container Registry) then click create new repository
* give it a name and make it private (or based on your need)
* hit create
<img width="881" alt="Screenshot 2024-01-06 at 10 48 36 AM" src="https://github.com/noubarhanno/experience-book/assets/42891844/1db8b2cb-2330-42a4-bdf9-d46cb0cc84c1">

***

### Create VPC
in this step we have to create a VPC that will contains all our resources in a single Virtual cloud private , here we are ensuring kind ofsecurity that our VPC resources is not exposed to another VPCs in our AWS account, we're going to add everything we're going to create in this VPC

<img width="1680" alt="Screenshot 2024-01-06 at 10 51 01 AM" src="https://github.com/noubarhanno/experience-book/assets/42891844/cc47fdad-677c-4c0a-8484-ac716daa8709">

**It is important to mention that choosing `VPC and more` option will create for you everything you need in order to make the VPC works**

the name that we give is going to be a prefix for the other resources that will automatically be created once you choose `VPC and more` option

**Be noticed also that deleting the VPC once you choose `VPC and more` option will delete automatically all the resources that's been created along with the VPC**

You can choose the number of avaibility zones you want for your VPC
to explain it more the VPC is going to run on specific region and each region will have physical datacenters which what we call it avaibility zones the reson why we need mutiple availability zones is that our resources is going to operate in multiple availability zones if one of them has goes down for some reason the other availability zone will operate to keep our resources running without any downtime

<img width="477" alt="Screenshot 2024-01-06 at 10 56 41 AM" src="https://github.com/noubarhanno/experience-book/assets/42891844/9a10ddab-d5cd-4570-bae4-857088c7e405">

it is also important to mention that in the CIDR block we're telling the VPC what is the range of IPs that we want to assign to our resources , the default will always start with 10.0.0.0/16 which is going to give us around 65000 ips , but choosing the default might minimize the scope as if other VPS has been created using this default setting it might minimize the number of IPs available for our resources so
**as a best practice try to change the first mask number form `10` to something else in my case to `25`**

**Good to know: that when we choose `25.0.0.0/16` only the last two mask numbers will change between `0` and `255`**

once you configure your VPC hit create


***


### Create a security group

Now we're in move advanced level in security groups we're going to create two security groups (as per my understanding) that could be considered as a best practice but first we need to understand what is the security group

#### Definition

Security group is a group where we configure specific restriction on the inbound and the outbound rules to tell the resource exactly where it should accept traffic from and where it should refuce it

#### Best practice

in order to understand why we need two security groups we need to understand the ecosystem of the final app how it's going to work

the ECS fargate service is going to contain the docker container from the image created inside the ECR , by default ECS service is going to be assigned with a public IP address to access the ECS service from the internet.
now the issue is that this IP address is not static means everytime you push new task definition and point to a new docker image tag and you update the serive to point to the new task definition revision with forcing new deployment it will assign new IP address to the service, 
in this case we have to put an application load balancer in the middle that will accept the traffic from the internet and forward this traffic to our ECS, 
the load balancer by default is going to have specific DNS name which is going to be our main entry to our ECS service and this load labancer is responsible to load balance the traffic across multiple tasks (in our ECS service) 
**the multiple tasks will be the configuration we set in the desired tasks field when we create a service in ECS cluster to identify how many tasks should run in the single service which our load balancer will be responsible to load balance the traffic across them**

the load balancer in this case will discover the new IP assign to the ECS service and will forward the traffic to it by hitting the DNS name of our load balancer in the url

now we understand the lifecycle , we knows that our ECS service should not accept traffic directly , instead it should follow the restriction we put in the load balancer according to the traffic that's why we have to create two security groups one to assign to the ECS service which will accept as an inbound rules all the trafic that comes from the security groups that is assigned to the load balancer and in the load balancer security groups we accept traffic that comes from https in all IP addresses until we reserve specific IP for our frontend application and change it later

<img width="1400" alt="Screenshot 2024-01-06 at 11 13 29 AM" src="https://github.com/noubarhanno/experience-book/assets/42891844/d443b513-ddc4-428d-a30a-24275d0fd295">

Below is the security group created for our Application load balancer

<img width="1403" alt="Screenshot 2024-01-06 at 11 14 04 AM" src="https://github.com/noubarhanno/experience-book/assets/42891844/66a94477-424a-46d1-8cd0-ea551cce1759">

And below the one that is created for our services

<img width="1403" alt="Screenshot 2024-01-06 at 11 15 03 AM" src="https://github.com/noubarhanno/experience-book/assets/42891844/772a08e1-cb50-4155-af15-8f9b9afff473">

if you can see we assigned the security group of the load balancer to the services security group inbound rules to accept traffic that comes through the load balancer only

### Create a target group

in this step we're going to create a target group which is going to contains the targets that the load balancer will control in our case it's going to be the ECS service

<img width="1676" alt="Screenshot 2024-01-06 at 11 37 49 AM" src="https://github.com/noubarhanno/experience-book/assets/42891844/4a5517cf-240b-4714-b19f-9fc0bc68a9f1">

it is mandatory to use `IP Addresses` as an option as our ECS service fargate is not going to act as an instance instead it's going to be a server less and it will be assigned with an ip address

it's worth noting here that the target group will be filled with different targets using the load balancer means the load balancer will be responsible to add new target based on the traffic to the ECS service

in the protocol section it's imporrant to mention the protocol and the port that our docker will be served from in our case it's going to be `HTTP` as protocol and `8000` as port

### create a public certificate

the public certificate here will be used to assign to load balancer when we tell it that you should listen to `HTTPS` protocol on port `443` so in order to request new certificate we need to do the following

* go to AWS Certificate manager
* choose `Public Certificate`

<img width="1152" alt="Screenshot 2024-01-06 at 11 45 09 AM" src="https://github.com/noubarhanno/experience-book/assets/42891844/4a9d0b9e-af6c-4193-8d6a-c054c46e97e2">

* then hit next
* choose fully qualified name , in my case i choosed `core-api-dev.secfinity.com` , as i will be serving my loadbalancer from `core-api-dev.secfinity.com`
* choose DNS verification method
* once you choose this method , the certificate will ask you to add a CNAME record in your DNS provider (in my case Cloudflare)
* hit create
* once the certificate is issued it will be in `pending verification` status until you take the CNAME target and CNAME value and create new record in cloudflare (or your DNS provider) in order to verify the owner ship of the qualified name you specified when you create the certificate

<img width="1317" alt="Screenshot 2024-01-06 at 11 49 23 AM" src="https://github.com/noubarhanno/experience-book/assets/42891844/2beeefb3-2bf6-4e07-bb29-eb4e94deec17">

* once the certificate is verified you can go to the next step

### Create load balancer

in this step you're going to create a load balancer with the following parameters

* Scheme (internet facing) as our load balancer will be used to access service from the public internet
* IP will be IPv4
* networking: 
> we have to choose our VPC that we created
> We have to choose our Security group we created
> we have to choose the subnet masks

<img width="1098" alt="Screenshot 2024-01-06 at 11 53 20 AM" src="https://github.com/noubarhanno/experience-book/assets/42891844/93c815da-3190-4236-bed8-ce91e5dc94c7">

> We have to choose the security group that we create it for the load balancer
> we have to choose below options which is the target group and we tell the load balancer that it should listen to `HTTPS` protocol and port `443` using the ceritificate that we created in the ACM (Certificates Manager)

<img width="1114" alt="Screenshot 2024-01-06 at 11 54 30 AM" src="https://github.com/noubarhanno/experience-book/assets/42891844/415f354d-a648-4cce-8656-1ef457d2be51">

**Note: the target group once it's assigned to load balancer cannot be reassigned to new load balancer**

once we create the load balanacer we are ready to provision new service for our docker image by following the steps below

### Push the first docker image

* first you need to build your docker image locally by using this command (make sure you have docker installed and the docker cli is exposed to the PATH)
> `docker build -t secfinity-core-dev .` where secfinity-core-dev is my docker image name
> if you build your docker this way it will create the docker image locally and tag it with `latest` if you want to manage the docker tag you can pass the docker image name this way `docker build -t secfinity-core-dev:1.0.0 .` in this case you are creating a version or specific tag to the local docker image
> now you need to optain an ECR login session in order to be able to push the built docker image to ECR for this you will need to do this
> `aws ecr get-login-password --region me-central-1 | docker login --username AWS --password-stdin 008368158681.dkr.ecr.me-central-1.amazonaws.com` Please note here that in order to use aws command you should configure your aws cli with your secret key and access key and the region to do this before you optain the ECR login do the following
> `aws configure` you will be prompted with multiple keys that you need to create in order to manage your AWS CLI , in order to optain an access key and secret key you will need to do the following
> > first create new IAM user and assign the required permissions to it
> > in this case the permission will vary based on your need and you'll need to struggle a bit to discover what will be the permission needed for each action
> > second you login to your user using (Account ID, User Name, Password) and go to `Security Credentials`

<img width="558" alt="Screenshot 2024-01-06 at 12 07 25 PM" src="https://github.com/noubarhanno/experience-book/assets/42891844/2e32b84b-8303-44d7-8907-c81f7a3fad23">

then go and create an acces key follow the screen shot below

<img width="1680" alt="Screenshot 2024-01-06 at 12 09 12 PM" src="https://github.com/noubarhanno/experience-book/assets/42891844/2a668ed9-e584-4794-90aa-31cb9bcd2159">

when you create new access key make sure to choose `Command Line Interface CLI` option as you will need to use this token for CLI access only for now it's very important to manage the access keys based on the need always

> Now you already configured the AWS and give it access using the access key you created , you will be able to use `aws` command SDK to perform the ECR login action in order to optain a login session using the step we mention above earlier
> once you optain a login and you get `Login Successeded` you will need to tag your ECR image with the same or different tag like `latest` or `1.0.0` or what ever you want to start with using the following command
> `docker tag secfinity-core-dev:latest 008368158681.dkr.ecr.me-central-1.amazonaws.com/secfinity-core-dev:latest` **Change latest to the tag you created when you build the docker image**
> last step is to push your docker image to ECR by the following command
> `docker push 008368158681.dkr.ecr.me-central-1.amazonaws.com/secfinity-core-dev:latest` again use the tag that you choose when you bild and when you tag the ECR image locally
> Once the ER pushed you will see the tag created in your ECR repository (the first. tag propably) then you will need to go inside it and copy the ARN as you will need it to create the task definition later

<img width="1659" alt="Screenshot 2024-01-06 at 12 16 29 PM" src="https://github.com/noubarhanno/experience-book/assets/42891844/ec0923ae-5e96-4907-9c4a-84bd23a8dbd3">


### Create Task Definition

you search for ECS and in the left pane you will see task definitions
* create new task definition and follow the options
* the most important thing to know is
> you need to choose fargate as `Fargate` is a self managed service that scale up and down and you don't need to manage it's hosting environment like EC2
> you need to choose the operating system/architecture and here it's very important to mention my scenario which is the following
> > when i build my docker image locally in my machine i choose `Linux/ARM64` as an architecture as i have macbook pro M1 chip but when i use github actions to build my docker machine i changed the OS/architecture to `Linux/X86_64` which is the difference between the two environment that runs the docker image on if you choose the wrong OS/Architecture probably you will have failure in running your Task with `uvicorn exec format error`

<img width="1680" alt="Screenshot 2024-01-06 at 11 58 09 AM" src="https://github.com/noubarhanno/experience-book/assets/42891844/2888eb08-714e-4510-86e3-4a2c826b4419">

> Choose in the container section the port that you expose in your docker image in my case was `8000`

<img width="1095" alt="Screenshot 2024-01-06 at 12 20 28 PM" src="https://github.com/noubarhanno/experience-book/assets/42891844/949cc205-ab9d-4e7c-aada-f64bf2ef1518">

> in the task definition you will need to play around the different architecture (vCPU, memory and so on) based on your need
> Then hit create. to have the first revision **Note: every time you create new task definition it will come as new revision`

### Create ECS Cluster

The ECS cluster is where you will need to create multiple or single service to run your task definition and also to manage the CICD from Github actions
go to ECS Clusters and hit create ECS Cluster choose a name and choose `AWS ECS Fargate` as an option and hit create 

### Create ECS Service

Navigate to your ECS Cluster and in the services section, hit create new Service give it a name and focus on the following

* Choose the task definition and choose the revision that you want to deploy
* choose in the networking section
> The VPC that you created
> The security Group that you created for your Services (not the load balancer one)
> Keep Public IP option enabled
> in the load balancer section Choose the load balancer from an existing options and choose the listeners from the existing options and also the target group from the existing options **Note: when you already create a service and you assign the listners, target group and the load balancer to it` you cannot choose it again in another service

<img width="1106" alt="Screenshot 2024-01-06 at 12 27 27 PM" src="https://github.com/noubarhanno/experience-book/assets/42891844/e50cfb28-e8f2-4fff-a647-56a0b4af1199">

> Hit Create and you task will start the deployment process
> Once the task is successfully deployed and it gives you the running state means you can now access the load balancer DNS Name to access your docker container app but wait

you will probably have unsecure connection when you access your Loadbalancer DNS name using https and that's because when we created our Certificate we're telling the browser that the loadbalancer will be accessed from core-api-dev as subdomain , which is not the case yet , in order to serve our load balancer from core-dev-api subdomain , we need to go to our DNS Resolver (provider) and add new record (CNAME with target `core-api-devz and value to `our Loadbalancer DNS Name` which you can have it from the configuration tab in the load balancer it self

now you have the app running with https protocol and pointing to your docker container

## Automating the deployment using github actions

Comes later
