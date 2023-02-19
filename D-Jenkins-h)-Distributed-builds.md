## Step 1 Create nodes

Create two nodes to ack as worker nodes for Jenkins

### Step 2 Create a user on nodes

Jenkins will depend on this user
* Then sudo su - 
* Create user using script
* cd /home/apollo
* Create a directory called node_data
* chown -R apollo:groupx /home/apollo/node_data

### Step 3 Install JAVA

`sudo add-apt-repository ppa:openjdk-r/ppa &&
sudo apt-get update &&
sudo apt-get install -y openjdk-11-jdk`

### Step 4 Install Maven 

`cd /tmp && sudo wget https://repo.maven.apache.org/maven2/org/apache/maven/apache-maven/3.8.6/apache-maven-3.8.6-bin.tar.gz && sudo tar -xzf apache-maven-3.8.6-bin.tar.gz -C  /opt/`

### Step 5 Set Env Variables to profile

`sudo echo "MAVEN_HOME=\"/opt/apache-maven-3.8.6\"" >> /etc/profile &&
sudo echo "JAVA_HOME=\"/usr/lib/jvm/java-11-openjdk-amd64\"" >> /etc/profile &&
source /etc/profile`

## Config Jenkins to use nodes for builds

1. Manage Jenkins, Manage nodes.  You will see only 1 "master" machine
2. Select new node give it a name (eg "jenkins_worker" ) then, select "permanent agent"
3. Number of executes: select 2 (If you need multiple jobs run at a time)
4. Root directory : the location of </home/apollo/node_data>
5. Labels give it a label, e.g nodelabel1
6. Usage (select use this node as much as possible)
7. Launch method:  select launch agent via ssh
8. Host (ip address for the node)
9. Create a new jenkins credentials- the credentials of user in node
10. Host Key verification: No host key verification Strategy
11. Keep the agent online as much as possible
12. Node Properties select tool location AND add java & maven locations the save 
13. Should successfuly connect and be online.
14. Verify worker node available
* Go to worker node
* cd /home/apollo/node_data (you will see a remoting.jar files) which means the worker was contacted by jenkins and is be ready to comply
15. Set a job to use the node

Go to a Jenkins job -> configure --> General tab ---> select Restrict where the project can be run. 
---->When you check and select the label for the node, eg nodelabel1 

This means the job will be run (the build will happen)  on the node machine

If you check the console output, you will see where the workspace for current job is located, in this case, the worker node
