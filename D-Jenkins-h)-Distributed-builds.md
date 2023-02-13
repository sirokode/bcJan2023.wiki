## Create nodes

Create two nodes to ack as worker nodes for Jenkins

### Create a user

Jenkins will depend on this user
* Then sudo su - 
* Create user using script
* cd /home/apollox
* Create a directory called node_data
* chown -R groupx:groupx /home/apollox/node_data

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

11. Look for manage nodes and you will see only 1 master mashine
12. Select new node give it a name (jenkins worker nodes) the select permanent agent
13. Number of executes: select 2 (If you need multiple jobs run at a time)
14. Root directory </home/apollox/node_data>
15. Labels give it a label, eg label1
16. Usage (select use this node as much as possible)
17. Launch method basically how to launch the slave (launch agent via ssh)
18. Host (ip address for node EC2)
19. Create jenkins credentials
20. No host key verification
21. Keep the agent online as much as possible
23. Node Properties select tool location AND add java & maven locations the save 
24. Should successfuly connect and be online.
25. When you go to cd /home/apollox/node_data (you will see remoting.jar files) which means the worker node will be ready!
26. Go to jenkins job -> configure --> General tab select Restrict where the project can be run. When you check and select label1 if you want to restrict where the job to be build will run on the node machine

