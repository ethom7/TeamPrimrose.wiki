# User Documentation

## User's Manual
###Using the Admin Tool
####Check and Install Required Dependencies
The Primrose application requires the following before running:
* Java JDK 1.8+
* Github access to clone repository

Assuming that Java is installed and properly configured on your system, the User’s Manual will detail how to run the application from an IDE, in this case Eclipse Mars.  Future versions of Eclipse should be similar enough to follow along.  

####Clone Source Repository
The first step to running the Primrose application is to open your preferred browser and navigate to the following link: [https://github.com/ethom7/TeamPrimrose ](https://github.com/ethom7/TeamPrimrose )

![](https://github.com/ethom7/TeamPrimrose/blob/master/static/resources/Manual%201.png)

From this screen click on the green button labeled, “Clone or download”, select “Download ZIP” and save the file to your computer.  

![](https://github.com/ethom7/TeamPrimrose/blob/master/static/resources/Manual%202.png)

Extract your downloaded ZIP folder to a directory of your choosing.  For convenience sake, I will extract to the Desktop.  

####Importing into Eclipse
Open your Eclipse IDE and click File, Import.

![](https://github.com/ethom7/TeamPrimrose/blob/master/static/resources/Manual%203.png)

On the popup window, open the Maven dropdown box and select “Existing Maven Projects” and 
click Next. 

![](https://github.com/ethom7/TeamPrimrose/blob/master/static/resources/Manual%204.png)

On the following window at the top right, click the Browse button and find the directory where you unzipped your downloaded file from the previous section.  Your screen should look similar to the following:

![](https://github.com/ethom7/TeamPrimrose/blob/master/static/resources/Manual%205.png)

Click Finish, and you should see the projects listed in the left panel in your Package Explorer window.  

####Running the Admin Tool

**Note: this steps assumes you have completed the installation instructions for Maven, listed below.  If you have not, please complete those steps before proceeding.**

Click on the adminTool project in your Package Explorer, right click and move over Run As.

![](https://github.com/ethom7/TeamPrimrose/blob/master/static/resources/Manual%206.png)

Selection “5 Maven build” and in the new popup window, in the “Goals” text box, enter the command:

`clean install`

![](https://github.com/ethom7/TeamPrimrose/blob/master/static/resources/Manual%207.png)

Click Apply, followed by Run.  The Console window will begin displaying information.  Wait for the build to complete as denoted by a “Build Success” display.  

![](https://github.com/ethom7/TeamPrimrose/blob/master/static/resources/Manual%208.png)

Now, right click again on adminTool in your package explorer, Run As, and select, “2 Java Application”.  A prompt may ask you to Select Java Application recommending App –companyA.  Select this and click Ok.  
You may now follow to onscreen prompts allowing you to 

1. Load users from .csv file
2. Set a user as inactive
3. Load inventory from .csv file
0. Exit

###Accessing the Client

Open your preferred browser and navigate to: [136.63.234.214:5926/client/](136.63.234.214:5926/client/)

An authorized username/password combination is required to access the client such as

    username: rosbeahnz398
    password: TeamPrimrose!1

Enter the credentials and click Submit in the lower left corner.  You will be presented with the landing page allowing you to view and edit user, employee, manager or inventory information, each under their respective buttons.

![](https://github.com/ethom7/TeamPrimrose/blob/master/static/resources/Manual%209.png)

When you are finished using the Primrose application, click Logout at the upper right corner of your screen.  



## Installation Instructions

###Install and Setup Maven
Overview: In order to install Apache Maven on Windows, you will first need to download the Maven zip file and unzip it in the directory you wish to install.  Finally you will configure Windows environment variables to complete the setup.  

First, make sure that JDK is installed and “JAVA_HOME” variable is added as a Windows environment variable.  In order to check that this variable exists:

1.	From the desktop, right click the Computer icon
2.	Choose Properties from the context menu
3.	Click the Advanced system settings link
![](https://github.com/ethom7/TeamPrimrose/blob/master/static/resources/Maven%20setup%201.png)
4.	Click Environment Variables.  In the section System Variables, find the JAVA_HOME environment variable if it exists.
![](https://github.com/ethom7/TeamPrimrose/blob/master/static/resources/Maven%20setup%202.png)
5.	If the variable does not exist click New and in the Edit System Variable (or New System Variable) window, specify the value of the JAVA_HOME environment variable and click OK to accept all changes.

Second, you will need to download Apache Maven from the [official website](http://maven.apache.org/download.cgi). Download the zip file and then unzip it to the folder you want to install Maven into.  Note the path of the directory where it is installed as you will need this in the following step. 

Third, you will need to add both M2_HOME and MAVEN_HOME variables in the Windows environment and have them point to your Maven folder.  These steps will be the same as checking the JAVA_HOME environment variable 

1.	From the desktop, right click the Computer icon
2.	Choose Properties from the context menu
3.	Click the Advanced system settings link
4.	Click Environment Variables.  In the section System Variables, click New and in the Edit System Variable (or New System Variable) window, specify the path of the M2_HOME and MAVEN_HOME variables as the path of the installation directory from the second step.  
![](https://github.com/ethom7/TeamPrimrose/blob/master/static/resources/Maven%20setup%203.png)
5.	Accept all changes by clicking OK

Fourth, you will need to append the Maven bin folder - %M2_HOME%\bin.  Click on the variable Path within the System Variables section and click edit.  On the edit environment variable window, click New and simply add “%M2_HOME%\bin” without the quotes and click OK to accept all changes.

![](https://github.com/ethom7/TeamPrimrose/blob/master/static/resources/Maven%20setup%204.png)

The last step is to verify everything has been set up correctly.  Open the command prompt and run the command, “mvn –version” without the quotes.  The current Maven version will be displayed if configured correctly.  


###Advanced REST Client Extension for Chrome
First open your Google Chrome browser and click Apps in the upper left hand corner.
![](https://github.com/ethom7/TeamPrimrose/blob/master/static/resources/Chrome%20setup%201.png)
Next click on the Web Store tab 
![](https://github.com/ethom7/TeamPrimrose/blob/master/static/resources/Chrome%20setup%202.png)
In the search bar on the top left, search for, “advanced rest client”.  Click “Add to Chrome” for the extension by Nir pictured as follows:
![](https://github.com/ethom7/TeamPrimrose/blob/master/static/resources/Chrome%20setup%204.png)
A new window will pop up and once again click, “add to chrome”.  You should be met with the following screen:
![](https://github.com/ethom7/TeamPrimrose/blob/master/static/resources/Chrome%20setup%205.png)
Once you click “Add Extension” in the above dialog box, the extension will be successfully added to Google Chrome.  


###Tomcat Setup
Overview: In order to setup Tomcat you will need to ensure JDK is installed, that your JAVA_HOME environment variable is setup and unzip tomcat to your desired directory.  

####Installing Tomcat
First, visit the [official website ](http://tomcat.apache.org/) for Apache Tomcat. On the left panel under Download, select your version of Tomcat you wish to install. 

![](https://github.com/ethom7/TeamPrimrose/blob/master/static/resources/Tomcat%20setup%201.png)

Choose the zip download in the Cores section:

![](https://github.com/ethom7/TeamPrimrose/blob/master/static/resources/Tomcat%20setup%202.png)

Download the zip file and unzip it to your preferred directory.  At this time, Tomcat is installed but configuration is still required.  

####Configuring Tomcat
Second, you will need to ensure you have JDK installed and that your JAVA_HOME environment variable is set.  If you already confirmed this for the Maven installation, you may skip this step.  Otherwise, a quick recap of how to check your environment variables is as follows:

1. From the desktop, right click the Computer icon
2. Choose Properties from the context menu
3. Click the Advanced system settings links
4. Click Environment Variables.  In the section System Variables, find the JAVA_HOME environment variable if it exists.  
5. If the variable does not exists click New and in the Edit System Variable (or New System Variable) window, specify the value of the JAVA_HOME environment variable.  The value is the path to the directory where JDK is installed (such as C:\Program Files\Java\jdk1.8.0). Click OK to accept all changes. 

Following the same steps as above, ensure that JAVA_JRE environment variable is also set to the directory where it is installed (such as C:\Program Files\Java\jre8).

Tomcat configuration files are in the folder “conf”.  By default Tomcat has configured TCP port as 8080 but if you wish to change this, open the server.xml file and change the port in the connector element.  

Next, you must configure running default servlets by opening the web.xml file.  Find the section on servlet and change the listings parameter from false to true as pictured below:

![](https://github.com/ethom7/TeamPrimrose/blob/master/static/resources/Tomcat%20setup%203.png)

Save your changes to the file once you are finished.  

####Start Tomcat Server

Open a command prompt and navigate to the bin folder in your installed Tomcat directory (for example D:\Tomcat\bin).  Enter the command:

`startup`

This starts the Tomcat server.  Your default browser may open, if not you will need to open it now.  Navigate to http://locacalhost:#### where #### is the port number you configured in the conf file (default is 8080).  A screen will display informing you that you have successfully set up and configured Tomcat. 

![](https://github.com/ethom7/TeamPrimrose/blob/master/static/resources/Tomcat%20setup%204.png)

####Stop Tomcat Server

Open a command prompt and navigate to the bin folder in your installed Tomcat directory (for example D:\Tomcat\bin). Enter the command:

`shutdown`

This will stop the Tomcat server. 


###Setup for MongoDB
In order to setup MongoDB you will need to first visit the [official website.](https://www.mongodb.com/download-center#community)
![](https://github.com/ethom7/TeamPrimrose/blob/master/static/resources/Mongo%20setup%201.png)
From the version dropdown selection, select “Windows Server 2008 R2 64-bit and later, with SLL support x64” and click on the download button and save the file to your computer. Run the installer, accepting the license agreement and selecting your preferred installation directory and complete the installation by clicking the Finish button.  

####Run MongoDB Community Edition

* **Set up the MongoDB environment**

MongoDB requires a data directory to store all data.  MongoDB’s default data directory path is \data\db.  Create this folder using the following commands from a Command Prompt:

`md \data\db`

You can specify an alternate path for data files using the –dbpath option to mongod.exe, for example:

`“C:\Program Files\MongoDB\Server\3.2\bine\mongod.exe” –dbpath d:\teset\mongodb\data`

If your path includes spaces, enclose the entire path in double quotes, for example:

`“C:\Program Files\MongoDB\Server\3.2\bin\mongod.exe” –dbpath “d:\test\mongo db data”`

* **Start MongoDB**

To start MongoDB, run mongod.exe. For example, from the Command Prompt:

`"C:\Program Files\MongoDB\Server\3.2\bin\mongod.exe"`

This starts the main MongoDB database process. The waiting for connections message in the console output indicates that the mongod.exe process is running successfully.

Depending on the security level of your system, Windows may pop up a Security Alert dialog box about blocking “some features” of C:\Program Files\MongoDB\Server\3.2\bin\mongod.exe from communicating on networks. All users should select Private Networks, such as my home or work network and click Allow access. 

* **Connect to MongoDB**

To connect to MongoDB through the mongo.exe shell, open another Command Prompt.

`"C:\Program Files\MongoDB\Server\3.2\bin\mongo.exe`



####Configure a Windows Service for MongoDB Community Edition
* **Open an Administrator command prompt**

Press the Win key, type cmd.exe, and press Ctrl + Shift + Enter to run the Command Prompt as Administrator. Execute the remaining steps from the Administrator command prompt.

* **Create directories** 
Create directories for your database and log files:

`mkdir c:\data\db`

`mkdir c:\data\log`

* **Create a configuration file**

Create a configuration file. The file must set systemLog.path. Include additional configuration options as appropriate.  For example, create a file at C:\Program Files\MongoDB\Server\3.2\mongod.cfg that specifies both systemLog.path and storage.dbPath:

`systemLog:`

`destination: file`

`path: c:\data\log\mongod.log`

`storage:`

`dbPath: c:\data\db`

* **Install the MongoDB service**

_Important: Run all of the following commands in Command Prompt with Administrative Privileges._

Install the MongoDB service by starting mongod.exe with the --install option and the -config option to specify the previously created configuration file. 

`"C:\Program Files\MongoDB\Server\3.2\bin\mongod.exe" --config `

`"C:\Program Files\MongoDB\Server\3.2\mongod.cfg" –install`

To use an alternate dbpath, specify the path in the configuration file (e.g. C:\mongodb\mongod.cfg) or on the command line with the --dbpath option.  If needed, you can install services for multiple instances of mongod.exe or mongos.exe. Install each service with a unique --serviceName and --serviceDisplayName. Use multiple instances only when sufficient system resources exist and your system design requires it.

* **Start the MongoDB service**

`net start MongoDB`

* **Stop or remove the MongoDB service as needed**

To stop the MongoDB service, use the following command:

`net stop MongoDB`

To remove the MongoDB service, use the following command:

`“C:\Program Files\MongoDB\Server\3.2\bin\mongod.exe” –-remove`

####Setting up User Authentication
The configuration file for MongoDB is located at “/mongodb.conf”.  By default, authentication is disabled when auth is commented out or not explicitly defined.  To take advantage of MongoDB’s internal authentication capabilities, uncomment the auth option by removing the # at the beginning of the line and set the value to true.

If you enable authentication, create a user administrator with credentials for use on the database.
* **Run the mongo command to open the shell:**

`mongo`

* **By default, MongoDB connects to a database called test.  Before adding any users, create a database to store user data for authentication:**

`use admin`

* **Use the following command to create an administrative user with the ability to create other users on any database.  For security, change mongo-admin and password to something secure.**

`db.createUser({user:”mongo-admin”, pwd: “password”, roles:[{role:”userAdminAnyDatabase”,db: “admin”}]})`

Keep these credentials in a safe place for future reference.  The output will display all the information written to the database except the password:

`Successfully added user: {`
`"user" : "mongo-admin",`
`"roles" : [{"role": "userAdminAnyDatabase", "db" : "admin" }]}'

* **Exit the mongo shell**

`quit()`

* **Test your connection to MongoDB with the credentials created in Step 3, using the admin database for authentication:** 

`Mongo –u mongo-admin –p –-authenticationDatabase admin`

The -u and -p --authenticationDatabase options in the above command are required in order to authenticate connections to the shell. Without authentication, the MongoDB shell can be accessed, but it will not allow connections to databases.  The mongo-admin user created in Step 3 is purely administrative based on the roles specified. It is defined as a user administrator for all databases, but does not have any database permissions itself. You may use it to create additional users and define their roles. If you are using multiple applications with MongoDB, set up different users with custom permissions for their corresponding databases.

* **As the mongo-admin user, create a new database to store regular user data for authentication.  The following example calls it user-data:**

`use user-data`

Permissions for different databases are handled in separate roles objects.  The example in Step 7 creates the user, example-user, with read-only permissions for the user-data database.

* **Create a new, non-administrative user to enter test data.  Change both example-user and password to something relevant and secure.**

`db.createUser({user: "example-user", pwd: "password", roles:[{role: "read", db: "user-data"}, {role:"readWrite", db: "example-db"}]})`

To create additional users, repeat Steps 6 and 7 as the administrative user, creating new usernames, passwords and roles by substituting the appropriate values.


###Setup for Robomongo
Robomongo is a GUI MongoDB client which arguably makes MongoDB significantly more user friendly to work with.  First, download the installer from the following link:

[https://download.robomongo.org/0.9.0/windows/robomongo-0.9.0-windows-x86_64-0786489.exe](https://download.robomongo.org/0.9.0/windows/robomongo-0.9.0-windows-x86_64-0786489.exe)

Run the installer, accepting the user license agreement and selecting your preferred destination directory.  Once the installation is complete open the program.  You will be presented with a screen _similar _to the following: 

![](https://github.com/ethom7/TeamPrimrose/blob/master/static/resources/Robomongo%20setup%201.png)

NOTE: This screen shows a connection to a MongoDB which is externally hosted on a server.  By default, this option will not exist for you.  You will need to click the Create link above and then will be presented with the following:

![](https://github.com/ethom7/TeamPrimrose/blob/master/static/resources/Robomongo%20setup%202.png)

Here you can supply a user friendly name for your connection which you are setting up, as well as the address whether locally or externally hosted, and the required port number.  Once this has been setup click save, which closes the current dialogue box. Finish by clicking the Connect button to establish connection to your configured MongoDB. 
Below, you can see that a configured MongoDB that is populated will display data in the leftmost panel of the Robomongo application. 

![](https://github.com/ethom7/TeamPrimrose/blob/master/static/resources/Robomongo%20setup%203.png)