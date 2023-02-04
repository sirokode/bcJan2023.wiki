How to install, configure and use jenkins

**JENKINS_HOME** is generally located in /var/lib/jenkins/

To set up Jenkins CI/CD Server, the following installs are  needed:

* Java
* Maven
* Jenkins

### Install Java
`sudo add-apt-repository ppa:openjdk-r/ppa`

`sudo apt-get update`

`sudo apt-get install -y openjdk-11-jdk`

### Install maven
//sudo wget https://dlcdn.apache.org/maven/maven-3/3.8.6/binaries/apache-maven-3.8.6-bin.tar.gz 

`cd /tmp &&
sudo wget https://repo.maven.apache.org/maven2/org/apache/maven/apache-maven/3.8.6/apache-maven-3.8.6-bin.tar.gz &&
sudo tar -xzf apache-maven-3.8.6-bin.tar.gz -C  /opt/`

### Set env variables (permanently)
`sudo echo "MAVEN_HOME=\"/opt/apache-maven-3.8.6\"" >> /etc/profile &&
sudo echo "JAVA_HOME=\"/usr/lib/jvm/java-11-openjdk-amd64\"" >> /etc/profile &&
source /etc/profile`

### Install Jenkins
`sudo wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add - &&
sudo echo deb https://pkg.jenkins.io/debian-stable  binary/ | sudo tee /etc/apt/sources.list.d/jenkins.list &&
sudo apt-get update &&
sudo apt-get install jenkins`

Jenkins should start as a service.

### Check service status via
`service jenkins status`

### Other status, restart commands
`sudo systemctl restart jenkins`

`sudo systemctl stop jenkins`

`sudo systemctl start jenkins`

`sudo systemctl status jenkins`

### Configure Jenkins
Access on browser at 8080 follow instructions to configure

