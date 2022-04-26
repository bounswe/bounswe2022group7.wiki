This page contains the findings that resulted from the research on AWS. Details can be found in [#142](https://github.com/bounswe/bounswe2022group7/issues/142)

# AWS

## What is an EC2 Instance?

An EC2 instance is described in [the Amazon documentation](https://aws.amazon.com/ec2/) as *secure and resizable compute capacity for virtually any workload*. Basically, it is a machine in the cloud which can be requested any time. Once requested, users can connect to this machine using their private key and the `ssh`. Users will be able to interact with the machine using the terminal of the machine.

When requesting the machine, the user can:
- Choose the **type of the machine**. Users can choose a machine from [different types of machines](https://aws.amazon.com/ec2/instance-types/?trk=66fcdab4-36b1-417c-a889-d09ae046b89f&sc_channel=ps&sc_campaign=acquisition&sc_medium=ACQ-P|PS-GO|Brand|Desktop|SU|Compute|EC2|TR|TR|Text&s_kwcid=AL!4422!3!590756285974!p!!g!!ec2&ef_id=CjwKCAjwsJ6TBhAIEiwAfl4TWC-Pw1K6I6Gl_lQHtpJzz0yIeuGSyAY5mqeaoGX-C2Q8J5beF4jo_xoC8HAQAvD_BwE:G:s&s_kwcid=AL!4422!3!590756285974!p!!g!!ec2) with different storage, CPU, RAM, GPU capacities.
- Choose the [**AMI**](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html). AMI is basically the image with which the machine is initialized.

## How can we deploy an dockerized app on an EC2 instance?
## Which EC2 image should be used for deploying a dockerized Flask or Django application?
## How can the application be accessed once it is deployed on the EC2 instance?
