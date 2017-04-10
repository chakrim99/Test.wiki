Faced an issue where Tomcat crashes with 15 min of the application being and put on performance testing. As an initial analysis, we have looked at the Tomcat logs and found nothing. But at this I know that, in case of a Docker instance, if there is no RAM memory available, the instance which is demanding the memory will be killed. But the instance which we were testing is an VM. With the help of the tools to run the performance testing, came to know that the Heap and the Memory are not utilized to the fullest, which means, neither the Heap nor the Memory are the issue to get killed.

To enable further debugging, we have added the below JVM arguments:
-XX:ErrorFile=/var/log/java/java_error%p.log
-XX:OnError="gcore %p; dbx - %p"

Actaully 'OnError' parameter didn't work, as we have a custom Tomcat.sh script, where the JVM arguments are defined separately within "". So to make it working added the 'OnError' parameter separately to the command which starts the Tomcat.

So after adding the above JVM arguments, we have triggered the test and as expected, the Tomcat instance has crashed.

To debug the issue, started search for the files /var/log/java/java_error%p.log and didn't find the file. Then started search for 

the core file
#find / -name "core" -ls
#ls -l /dev/core
#ls -l /var/lib/systemd/coredump/

