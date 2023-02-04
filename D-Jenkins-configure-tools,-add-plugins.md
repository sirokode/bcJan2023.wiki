## Global Tool Configurations

Configure both JDK and Maven, build tools that Jenkins depends

Will add 
* Java JDK
* Maven

Got to Manage Jenkins -> Global Tool Configutations

### Add Jdk

Navigate to JDK

* Name the jdk
* Enter JDK location ( may use echo $JAVA_HOME to locate java home)

### Add Maven
Got to Manage Jenkins -> Global Tool Configutations

Select Add Maven
* Enter name and Maven location

## Plugin Configuration

Go to Manage Jenkins, Manage plugins

### To Add a Plugin
Select Available Plugins from menu
Search by name, Add, Install without restart

### Commonly used ones
* pmd ( Warnings Next generation)
* corbetura
* pipeline
* Parameterized trigger

