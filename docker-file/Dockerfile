FROM ubuntu:latest

#set working directory in image
WORKDIR /app

#copy files from host file system to images file system
COPY . /app

#Install necessary packages
RUN apt-get update && apt-get install -y python3 python3-pip

#set environment variables
ENV NAME World

#Run a command to start application
CMD ["python3", "app.py"]