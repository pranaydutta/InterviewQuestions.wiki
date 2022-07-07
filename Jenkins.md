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




  

