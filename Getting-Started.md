## Required tools and Development Environment setup

1. Java SE Development Kit 8u92 : [Java SE Development Kit 8 Downloads](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).
1. Eclipse IDE for Java EE : [Eclipse IDE for Java EE Developers](http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/mars2).
1. Apache Maven 3.3.9 : [maven-3/3.3.9](https://archive.apache.org/dist/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.zip)
1. Wildfly-10.0.0.Final : [wildfly 10.0.0.Final](http://wildfly.org/downloads/).
1. Git : [Git](https://git-scm.com/downloads).

**Installing Eclipse for JEE Developers and Java SE 8**

Extract the downloaded archive into an eclipse directory from the steps:
* C:\Users\{system.username}\eclipse: Extract it here if you are on Windows.
* /home/usr/{system.username}/eclipse: Extract it here if you are on Linux.
* /Users/{system.username}/eclipse: Extract it here if you are on Mac OS X.

Install JDK 8 on the operating system of your choice using the following instructions:

On Windows, this is a monitored installation initiated with an executable file:
* Execute the downloaded file and wait until you reach the next installation step
* On the installation-step window, pay attention to the destination directory and change it to C:\java\jdk1.8.X_XX (X_XX refers to the latest current version here. We will be using jdk1.8.0_92 in this project. Also, it won't be
necessary to install an external JRE, so uncheck the public JRE feature.)

On Linux/Mac, perform the following steps:
* Download the tar.gz archive corresponding to your environment
* Change the current directory to where you want to install Java. For easier instructions, let's agree on the /usr/java directory
* Move the downloaded tar.gz archive to this current directory
* Unpack the archive with the following command line targeting the name of your archive: tar zxvf jdk-xxx-linux-i586.tar.gz (this example is for a binary archive corresponding to a Linux x86 machine).

You must end up with the /usr/java/jdk1.8.0_92 directory structure that contains the /bin, /db, /jre, /include subdirectories.

**Installing Apache Maven**

Detailed steps are:
    
Ensure JAVA_HOME environment variable is set and points to your JDK installation.
* Extract distribution archive in any directory: unzip apache-maven-3.3.9-bin.zip or tar xzvf apache-maven-3.3.9-bin.tar.gz
* Add the bin directory of the created directory apache-maven-3.3.9 to the PATH environment variable.
* Confirm with mvn -v in a new shell. The result should look similar to : 

**************************************************************************************************
    Apache Maven 3.3.3 (7994120775791599e205a5524ec3e0dfe41d4a06; 2015-04-22T04:57:37-07:00)
    Maven home: /opt/apache-maven-3.3.3
    Java version: 1.8.0_45, vendor: Oracle Corporation
    Java home: /Library/Java/JavaVirtualMachines/jdk1.8.0_45.jdk/Contents/Home/jre
    Default locale: en_US, platform encoding: UTF-8
    OS name: "mac os x", version: "10.8.5", arch: "x86_64", family: "mac"
****************************************************************************************************