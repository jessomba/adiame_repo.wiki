## Required tools and Development Environment setup

```
1. Java SE Development Kit 8u92 : [Java SE Development Kit 8 Downloads](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).
1. Eclipse IDE for Java EE : [Eclipse IDE for Java EE Developers](http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/mars2).
1. Apache Maven 3.3.9 : [maven-3/3.3.9](https://archive.apache.org/dist/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.zip)
1. Wildfly-10.0.0.Final : [wildfly 10.0.0.Final](http://wildfly.org/downloads/).
1. Git : [Git](https://git-scm.com/downloads).
```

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

******************************************************************************************* 
    Apache Maven 3.3.3 (7994120775791599e205a5524ec3e0dfe41d4a06; 2015-04-22T04:57:37-07:00)
    Maven home: /opt/apache-maven-3.3.3
    Java version: 1.8.0_45, vendor: Oracle Corporation
    Java home: /Library/Java/JavaVirtualMachines/jdk1.8.0_45.jdk/Contents/Home/jre
    Default locale: en_US, platform encoding: UTF-8
    OS name: "mac os x", version: "10.8.5", arch: "x86_64", family: "mac"
*******************************************************************************************

**Installing WildFly Application Server 10**

Once installed the JDK, you have to set the JAVA_HOME environment variable accordingly. See the previous sections if you don’t know how to do it.

Once downloaded, extract the archive to a folder and you are done with the installation: 
* unzip wildfly-10.0.0.Final.zip

Note : Linux users should be aware that running WildFly as the root user could lead to security breaches; therefore if you installed the application server in a folder owned by root (e.g. /usr/share), change its ownership so that it can be executed by another user without super-user privileges. 

* You can optionally set the JBOSS_HOME environment variable to the location where WildFly is installed. This will enable starting the application server, which is located on a different path of your file system. 

For example Linux users: export JBOSS_HOME=/usr/share/wildfly-10.0.0.Final

Change directory to $JBOSS_HOME /bin : 
* In order to start the application server in standalone mode execute: ./standalone.sh
* To start the application server using the default configuration in "domain" mode, execute: ./domain.sh

You can verify that the server is reachable from the network by simply pointing your browser to the application server's welcome page, which is reachable by default at the following address: 

* [http://localhost:8080](http://localhost:8080)


**Installing GIT**

To install GIT for Linux and Solaris, execute the suggested installation commands using the system's native package manager.

For Mac OS X, double-click on the downloaded **dmg file to extract the package on your hard
drive. Navigate to the extracted directory and double-click on the pkg file. Select all the default
options, one step after an other, up to the Successful Installation screen. Close the screen.

For Windows, execute the downloaded program and follow the default options for every step
up to these screens:

* Adjusting your PATH environment: Select the Use Git from the Windows Command Prompt option
* Choosing the SSH executable: Select the Use OpenSSH option
* Configuring the line endings conversions: Select the Checkout Windows-style and commit Unix-style line endings options
* Configuring the terminal emulator to use Git Bash: Select Use Windows' default console window
* Configuring experimental performance tweaks: Don't tick the Enable file system caching checkbox

Let the installation finish and click on the Finish button.
For verification, open your terminal and enter the following command: git --version
This command should display the installed version.

**Configuring Eclipse for Java 8, Maven 3, and Wildfly 10**

This section entails configuration technics to develop efficiently on Eclipse with Java, Maven, and wildfly.

_Customization of the eclipse.ini file_

In the Eclipse directory, where you have previously extracted the Eclipse archive, you
can find the eclipse.ini file. It is a text file that contains a few command-line
options in order to control the Eclipse startup.

The Eclipse community recommends to specify the path to our JVM here. Hence, depending on your system, add the following two lines at the top of the file:

For Windows, add the following:

-vm                                                                                                                  
C:\java\jdk1.8.0_92\jre\bin\server\jvm.dll

For Linux/Mac, add this:

-vm                                                                                                                  
/usr/java/jdk1.8.0_92/jre/lib/{your.architecture}/server/libjvm.so

just before (in the eclipse.ini file) : --launcher.appendVmargs

_Check the JRE definitions_

Here, a couple of settings need to be verified in Eclipse:

* Open the Preferences menu under Window (on Mac OS X the Preference menu is under the Eclipse menu).
* In the navigation panel on the left-hand side, open the Java hierarchy and click on Installed JREs under Java.
* On the central screen, remove any existing JREs that you may already have.
* Click on the Add… button to add a standard JVM.
* Enter C:\java\jdk1.8.0_92 (or /usr/java/...) as JRE home.
* And enter jdk1.8.0_92 as JRE name.

Note : We tell Eclipse to use the Java Runtime Environment of JDK 8.

_Now, we will check the compiler compliance level_ :

* In the navigation panel, click on Compiler under Java.
* Check that the Compiler compliance level is set to 1.8 in the drop-down list.

_After this, we need to check the Maven configuration_ :

* Still in the navigation panel of the Preferences menu, open the Maven hierarchy and navigate to Maven | Installations.
* We will specify here which Maven installation we plan to use. For the purpose of this project, the embedded Maven will be perfect. Or if you want to use the previous installed maven, click on Add. Then in : 
   - Installation Home put : C:\apache-maven-3.3.9
   - Installation Name put : apache-maven-3.3.9
* Back in the navigation panel, go to Maven | User Settings.
* Set the local repository to <home-directory>/.m2/repository.
* For the User Settings field, create a settings.xml file in the .m2 directory: <home-directory>/.m2/settings.xml.
* Edit the settings.xml file and add the following block:

```
<settings xmlns="http://maven.apache.org/SETTINGS/1.1.0"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.1.0
http://maven.apache.org/xsd/settings-1.1.0.xsd">
  <profiles>
    <profile>
       <id>compiler</id>
       <properties>
         <JAVA_HOME>C:\java\jdk1.8.0_92</JAVA_HOME>
       </properties>
   </profile>
 </profiles>
 <activeProfiles>
 <activeProfile>compiler</activeProfile>
 </activeProfiles>
</settings>
```


Note : If you are not on a Windows machine, change JAVA_HOME in this file to your JDK installation directory (/usr/java/
jdk1.8.0_92).

* Go back to the navigation panel and click on Maven. Then tick the following :
 
 - Do not automatically update dependencies from remotes repositories.
 - Debug output
 - Download Artifacts Sources
 - Download Artifacts JavaDocs
 - Update maven projects on startup

* Click on OK to save these configuration changes.



**Configuring GIT in Eclipse**

in progress ...


