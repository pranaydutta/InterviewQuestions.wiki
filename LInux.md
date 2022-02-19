cat command
===========
To create file
cat >file1  :press enter,after that you can write your content,To exit press clt+d

You can check file name with below command
ls
To check content
 cat file1

To add some content in file1
 cat >>file1 and press "enter" and add content and exit by "clt+d"

To add multiple file in single file: 
cat file1 file2 >filex

now you can check with cat filex,it will show all content from file1 and file2


To copy content from file1 to file2
cat file1 >file2 here file2 content will be removed and add only file1 data

To see data in botom to TOP
tac file1



Touch command:
Purpose of touch command for timestamp
stat file1  it will show access,modify and change timestamp

To change access timestamp: 
touch -a file1
To change modify timestamp:
touch -m file1
To see timestamp
>stat file1


To see hidden file:
>ls -a

To see all file with details:
>ls -l

To see all command history
history

if you want to print working directory

>pwd
To create hidden file and dir
---------------------------------
>cat .file1
>cat mkdir .dir1
 To Copy file1 to file2
-------------------------------
>cp file1 file2

To cut and paste in different directory
>mv file1 dir1

To rename the file
--------------------
>mv file1 myfile

To check system details
>hostname

To check ip address
>ifconfig

To start the service
chkconfig httpd on(Here apache server will be on,if computer restarting)

if we want to check software installed or not
>which httpd(it will show the version,if installed)

To show show user.
whoami

To search 
> grep root /root/passwd .it will show all the root word in passwd file





 
