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
3.After installing plugin ,you can see option for Manage and Assign Roles in manage jenkins and you can add role in global labels and projects label






  

