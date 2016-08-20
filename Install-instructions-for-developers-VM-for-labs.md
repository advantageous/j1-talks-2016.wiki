We need a developer image for the labs.

The developer image needs:

* Java SDK
* git
* Intellij
* docker
* gradle 


We will keep the source code for the labs in this repo.
We can use labels and branches for lab vs solution (where solution is the finished solution to the lab).

We will use the following images which can be launched via docker

* cassandra
* grafana/statsd/influxdb
* elk

The [Oracle JavaOne lab setup states](https://drive.google.com/file/d/0B5Jn8QdrsHW9Q3Z1cEgxd2gyNUhZYThPRkZhN3hCQnJ3ZEVn/view?usp=sharing) that the laptops for the lab will have 16 GB of memory.

> The HOL owner or staging developer is responsible for delivering a finished VirtualBox image, complete with a PDF of the lab manual on the user desktop.

We must create an VirtualBox image.

To do so we will use [Ubuntu Desktop 16](http://www.ubuntu.com/download/desktop/contribute/?version=16.04.1&architecture=amd64) to setup a development environment. 


## Virtual Box

Open VirtualBox and create a new image based on the Ubuntu desktop iso.

* 9 GB of RAM
* 16 GB of disk space dynamically expandable. 
* 8 CPUs

Names
* Your name: JavaOneReakt
* Your computer name: java1-reakt
* Username: dev
* Password: javaonereakt!
* Login automatically true



## Install git

```
sudo apt-get update
sudo apt-get install -y git
```


## Install Java 8
```
sudo apt-get install python-software-properties
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install -y oracle-java8-installer
```

## Install IntelliJ
```
wget https://download.jetbrains.com/idea/ideaIC-2016.2.2.tar.gz
mv ideaIC-2016.2.2.tar.gz ~/Desktop/tools
tar -C ~/Desktop/tools -zxvf ~/Desktop/tools/ideaIC-2016.2.2.tar.gz 
mv ~/Desktop/tools/idea-IC-162.1628.40/ ~/Desktop/tools/idea
rm ~/Desktop/tools/ideaIC-2016.2.2.tar.gz
 ~/Desktop/tools/idea/bin/idea.sh 
# Disable plug-ins that we do not use
```

## Install Gradle
```
curl -s https://get.sdkman.io | bash
source /home/dev/.sdkman/bin/sdkman-init.sh 
sdk install gradle 2.4
```

## All
```
# git
sudo apt-get update
sudo apt-get install -y git

# java8
sudo apt-get install python-software-properties
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install -y oracle-java8-installer

# idea
wget https://download.jetbrains.com/idea/ideaIC-2016.2.2.tar.gz
mv ideaIC-2016.2.2.tar.gz ~/Desktop/tools
tar -C ~/Desktop/tools -zxvf ~/Desktop/tools/ideaIC-2016.2.2.tar.gz 
mv ~/Desktop/tools/idea-IC-162.1628.40/ ~/Desktop/tools/idea
rm ~/Desktop/tools/ideaIC-2016.2.2.tar.gz
~/Desktop/tools/idea/bin/idea.sh 

# gradle
curl -s https://get.sdkman.io | bash
source /home/dev/.sdkman/bin/sdkman-init.sh 
sdk install gradle 2.4

```
