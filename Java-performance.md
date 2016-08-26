
# Java performance
> How to use the -XX:+PrintFlagsFinal to find out your heap size detail

## Window
> java -XX:+PrintFlagsFinal -version | findstr /i "HeapSize PermSize ThreadStackSize"


## Mac Os
> java -XX:+PrintFlagsFinal -version | grep -iE 'heapsize|permsize|threadstacksize'


## Ubuntu
> java -XX:+PrintFlagsFinal -version | grep -iE 'HeapSize|PermSize|ThreadStackSi



***

## JConsole
> https://docs.oracle.com/javase/8/docs/technotes/guides/management/jconsole.html


***

#java visual vm
> {JAVA_HOME}/jdk/bin/jvisualvm.exe

https://visualvm.java.net/gettingstarted.html?Java_VisualVM




## VisualVM Eclipse Plugin
> http://stackoverflow.com/questions/16587711/how-to-run-visualvm-eclipse-plugin
> http://tomcat.apache.org/tomcat-6.0-doc/monitoring.html
> https://blog.idrsolutions.com/2013/05/setting-up-visualvm-in-under-5-minutes/



# Keyword

### heap dump
>"heap dump snapshot", which is essentially a complete dump of all the objects in the Java heap at a given time.


***



## Java Management Extensions (JMX) Technology
> http://www.oracle.com/technetwork/articles/java/javamanagement-140525.html