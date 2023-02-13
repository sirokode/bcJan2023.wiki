## Create nodes

Create two nodes to ack as worker nodes for Jenkins

### Create a user

Jenkins will depend on this user

Create a work folder

### Install JAVA

`sudo add-apt-repository ppa:openjdk-r/ppa &&
sudo apt-get update &&
sudo apt-get install -y openjdk-11-jdk`

### Install Maven 

`cd /tmp ; sudo wget https://dlcdn.apache.org/maven/maven-3/3.8.6/binaries/apache-maven-3.8.6-bin.tar.gz
cd /tmp ; sudo tar -xzf apache-maven-3.8.6-bin.tar.gz -C  /opt/`

### Set Env Variables to profile

`sudo echo "MAVEN_HOME=\"/opt/apache-maven-3.8.6\"" >> /etc/profile &&
sudo echo "JAVA_HOME=\"/usr/lib/jvm/java-11-openjdk-amd64\"" >> /etc/profile &&
source /etc/profile`

## Config Jenkins to use nodes for builds
