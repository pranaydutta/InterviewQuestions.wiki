1.How to start jenkins with below with http://localhost:8080/restart
     Then Go to Manage Jenkins -> "Install as Windows service" -> install

2.Below are options to start and stop jenkins
On Windows
Go to the Jenkins installation, open the cmd and run:

To stop:

 jenkins.exe stop
To start:

 jenkins.exe start
To restart:

 jenkins.exe restart


3.How to change home directory for jenkins.
Ans: Default path is C:\Users\PRANAY\.jenkins(you check Manage jenkins->Configure System,You can check Home directory)
step1: Create new folder,where we want o make home directory(E:\Installation\jenkinshome)
step2: copy all contents from C:\Users\PRANAY\.jenkins to E:\Installation\jenkinshome
step3: set system variable as "JENKINS_HOME=E:\Installation\jenkinshome"
step4: check in  jenkins->Configure System,You can check Home directory,If not showing new directory,then do below step
step5. check .bash_profile file is available in  C:\Users\PRANAY,if available the open in notepad and add below command
export JENKINS_HOME=E:\Installation\jenkinshome 
step6: restart jenkins

4. How to start jenkins in different port 
Ans: java -jar -hTtpPort=8081

5.How to create user
Ans:manage jenkins->managae user->create user

Problem:Here new user has all acces which has admin,So this is not good,We need like,tester has some access,Manage has some other access,so for this,we need to add "role strategy plugin"
 here you add plugin in two ways
1. add from manage plugin from jenkins UI
2.search in google download .hpi file and placed in E:\Installation\jenkinshome\plugins and restart
3.After installing plugin ,you can see option for Manage and Assign Roles in manage jenkins and you can add role in global labels and projects label.


Basic configuration:
Navigate to Manage Jenkins->configure System->System Message
in System Message,you can give any message,it will show in home page of jenkins,you can give in html format also
 if html format is not working,then do below configuration.
Manage Jenkins->Configure SGlobal Security->Markup Formatter*(change plain text to Safe HTML)..

Quiet period:This option is for non zero value newly ,triggered builds of this project will be added to the queue, but Jenkins will wait for the specified period of time (in seconds) before actually starting the build.

SCM checkout retry count: It will retry to checkout from SCM,if fail to checkout .

Restrict project naming:This option will restrict to for project naming conventions,you can give any random project name

How to run job remotely:
1.create freestyle project 
2.click on configure
3.checked option for  Trigger builds remotely (e.g., from scripts)
4.give any token in Authentication Token section
5.copy generated url "JENKINS_URL/job/Testproject3/build?token=TOKEN_NAME",change JENKINS_url WITH YOUR URL(localhost:8080) and TOKEN_NAME=generated tocken in Authentication Token section
5.run through browser,you can also run through another system by changing ip address.

> if sh command is not working ,then add E:\Installation\Git\bin\sh.exe in Shell executable.

Working with jenkins cli:
1.execute http://localhost:8081/cli/(here you can see command)
2.you can see this command "java -jar [jenkins-cli.jar](http://localhost:8081/jnlpJars/jenkins-cli.jar) -s http://localhost:8080/"
3.need to download jenkins-cli.jar 


> To add checkbox,radio buttob,Text field,Add "extended choice parameter"

>Pass parameter to another job.

How to pass values to parameters from one job to another job
Step 1 : Start Jenkins
Step 2 : Manage Jenkins - Manage Plugins
Step 3 : Create a parametrised job
Step 4 : Create a new upstream job
Step 5 : In Post Build Actions -    
Select - Trigger parameterised build on other projects   
Pass the parameters







  

