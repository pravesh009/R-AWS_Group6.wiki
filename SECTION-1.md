# SIMPLE PHOTOSITE using RUBY on Rails

EC2 instance link –

## SECTION 1. Intro and Purpose
### •	Describe your Project
This document describes a small photo website built with Ruby on Rails (RoR) and the Sqlite3 database.

The goal of this project is to teach you to cloud computing (EC2), Infrastructure as a Service (AWS), data storage (S3), containerization (Docker), databases (SQLlite), RubyMine, and other related topics.

Users, Photos, and Comments are the three things that make up our database. The following is the relationship between these entities:

* A User can have many photos and many Comments
* A Photo belongs to one User and has many Comments
* A Comment belongs to one User and one Photo


The website has two unique URIs. One is the user/index, which lists all of the database's users. The other is photo/index/:id, where the id argument is the User Id, and it displays all of the Photos linked with that User Id, as well as all of the comments for that photo, along with the author of each comment.

### •	URL to YouTube Video (that features going over how you created your EC2 configured instance)


### •	Discuss how your group discovered how to create a Docker Container and show how it was made

We began by reading all of the commands that are used to create, show, and run the image. Then, in the Docker Hub, we created an ID. Following that, we went over how to install Docker on both a local and AWS EC2 server. We also talked about the challenges we can face when dealing with dockers.
We next created docker files and docker-compose.yaml files, in which we provided all of the application's requirements. Then, by creating a repository, we created an image and published it to the Docker Hub. After that, we installed docker on an AWS EC2 Ubuntu server, pulled the repository, and ran the app.


***Creating a Docker Image locally and pushing it to Docker Hub Repo***

Create a Dockerfile using the following commands:

1.	FROM ruby:2.6.6
2.	
3.	WORKDIR /usr/src/app
4.	COPY Gemfile* ./
5.	RUN bundle install
6.	COPY . .
7.	
8.	RUN curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | apt-key add -
9.	RUN echo "deb https://dl.yarnpkg.com/debian/ stable main" | tee /etc/apt/sources.list.d/yarn.list
10.	RUN apt-get update -qq && apt-get install -y yarn
11.	RUN yarn install
12.	
13.	EXPOSE 3000
14.	CMD ["rails", "server", "-b", "0.0.0.0"]


**Now build the image using the following command in our terminal :**

**docker build -t pravesh93/photosite-app -f DockerContainer/Dockerfile .**

**In the terminal, use the following commands to launch a container from the newly built image:**

**docker run -p 3000:3000 pravesh93/photosite-app**

Using the "pravesh93/photosite-app" image you prepared in Step #2, run the command above to build a docker container. Docker daemon is told to operate this container in "daemon mode" using the "-d" flag.
To learn about all of the commands that Docker supports, refer to the [Official Docker Documentation](https://docs.docker.com/engine/reference/commandline/docker/).

**Publishing the Docker Image**

We run the following in the command line

**docker login**

This will prompt you to enter your Docker Hub username and then password so that you.
Next we push our Docker image to the registry with the following

**docker push pravesh93/photosite-app**

Now this image is available via the internet so we will be able to pull it on our EC2 instance.
[Here](https://reflectoring.io/aws-deploy-docker-image-via-web-console/) is the tutorial that we followed to create the Dockerfile and publish it.

## SECTION 2. Demonstration of Application working

### •	SHOW A SEPERATE SCREEN SHOT FOR each new screen a user sees in using your application on the EC2 deployment featuring YOUR personal Docker Container in YOUR AWS account (not a group mates) --everything is individual work except figuring out how to make a container (you make your own do not share a container)

### •	Usage inside the Amazon AWS console - https://github.com/rinypanoop/PhotoSite/wiki/Usage-inside-the-Amazon-AWS-console
This article covers the monitoring graphs for the EC2 instance's CPU utilization, CPU credit usage, CPU credit balance, count of Network packets In and Out, and so forth. Over the previous 12 hours, we took the following monitoring graphs of our EC2 instance.
The CPU utilization, Disk Read, and other metrics are shown in the screenshot below (Bytes).

Next, we get the monitoring of the CPU credit usage, CPU credit balance.

In addition to these monitoring graphs, we tried to get the Cost Management and Cost and Usage Reports under the Billing section of AWS management console. But to my AWS Educate account, I was denied the permissions for the same.

## SECTION 3. Discussion of anything NOT working

Project working as per expectation.


## SECTION 4. YouTube URLs
### •	Setup of EC2 instance with Ruby on Rails 
### •	Setup of EC2 instance with PhotoSite files on S3
### •	AWS console where deploy EC2 instance
### •	PhotoSite in the browser 2 urls now deployed on AWS and working

## SECTION 5. Special ISSUE 1
### •	What happens when an instance stops running? - https://github.com/rinypanoop/PhotoSite/wiki/Special-Issue-1
Solution –
When we stop an instance, all of its data as well as its running state are lost. Back up your data and running instances to persistent storage to avoid losing them. For this type of storage, AWS offers the S3 persistent storage capability. If necessary, we'll be able to restore using the backed-up image. When the instance is paused, we can make changes to it. We will be charged based on the alterations we make.

Follow the instructions below to produce a backup/AMI image from an EC2 instance.

## SECTION 6. Special ISSUE 2 - https://github.com/rinypanoop/PhotoSite/wiki/Special-Issue-2

### •	What happens when you reboot an instance and what can you do?
Solution –
When we reboot an EC2 instance, the EC2 instance's allocated IP is lost, and a new IP is assigned to it automatically following the reboot. We are unable to share the IP address as a result of this. AWS provides elastic IPs that can be connected with an EC2 instance to alleviate this problem. Even after a reboot, the elastic IP will not be modified or lost. One Elastic IP (EIP) address can be paired with a running instance for free. If you associate more EIPs with that instance, you will be paid on a prorated basis for each new EIP connected with that instance.

The instructions below describe how to assign and associate Elastic IPs to an EC2 instance.



