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

