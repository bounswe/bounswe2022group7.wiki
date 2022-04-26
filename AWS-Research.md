This page contains the research we made on AWS. Details can be found in [#142](https://github.com/bounswe/bounswe2022group7/issues/142).

# AWS

## What is an EC2 Instance?

An EC2 instance is described in [the Amazon documentation](https://aws.amazon.com/ec2/) as *secure and resizable compute capacity for virtually any workload*. Basically, it is a machine in the cloud which can be requested any time. Once requested, users can connect to this machine using their private key and the `ssh`. Users will be able to interact with the machine using the terminal of the machine.

When requesting the machine, the user can:
- Choose the **type of the machine**. Users can choose a machine from [different types of machines](https://aws.amazon.com/ec2/instance-types/?trk=66fcdab4-36b1-417c-a889-d09ae046b89f&sc_channel=ps&sc_campaign=acquisition&sc_medium=ACQ-P|PS-GO|Brand|Desktop|SU|Compute|EC2|TR|TR|Text&s_kwcid=AL!4422!3!590756285974!p!!g!!ec2&ef_id=CjwKCAjwsJ6TBhAIEiwAfl4TWC-Pw1K6I6Gl_lQHtpJzz0yIeuGSyAY5mqeaoGX-C2Q8J5beF4jo_xoC8HAQAvD_BwE:G:s&s_kwcid=AL!4422!3!590756285974!p!!g!!ec2) with different storage, CPU, RAM, GPU capacities.
- Choose the [**AMI**](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html). AMI is basically the image with which the machine is initialized.

## How can we deploy a dockerized app on an EC2 instance?

I found two useful guides for deploying dockerized apps on EC2 instances:
- Guide 1: [Running Docker on AWS EC2](https://medium.com/appgambit/part-1-running-docker-on-aws-ec2-cbcf0ec7c3f8).
- Guide 2: [Deploying Node.js Apps to AWS EC2 with Docker](https://stackabuse.com/deploying-node-js-apps-to-aws-ec2-with-docker/).

Amazon also has another service called [ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html) with which dockerized apps can be deployed on the cloud. From the project description, it sounds like we are not supposed to use this. Instead we need to use EC2. Still, more information about the ECS can be found in the following links:
- [Creating a container image for use on Amazon ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/create-container-image.html)
- [Deploying Docker containers on ECS](https://docs.docker.com/cloud/ecs-integration/)

## Which EC2 image should be used for deploying a dockerized Flask or Django application?

I am not sure about this questions yet. In [the guide 1](https://medium.com/appgambit/part-1-running-docker-on-aws-ec2-cbcf0ec7c3f8) linked above, a Linux 2 image is used and docker-related packages are installed after the machine is requested. It is quite likelt that we will do something similar, maybe with another operation system.

## How can the application be accessed once it is deployed on the EC2 instance?

Once the machine is created, a `public dns` will be used to connect to it with `ssh`. In the "Connecting to Your EC2 Instance" section of [the guide 2](https://stackabuse.com/deploying-node-js-apps-to-aws-ec2-with-docker/) linked above, you can see:
- How to connect to the terminal of the EC2 instace with `ssh`
- How to run the docker app
- How to access the app once it is deployed