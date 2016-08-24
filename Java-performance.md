
# Java performance
> How to use the -XX:+PrintFlagsFinal to find out your heap size detail

## Window
> java -XX:+PrintFlagsFinal -version | findstr /i "HeapSize PermSize ThreadStackSize"


## Mac Os
> java -XX:+PrintFlagsFinal -version | grep -iE 'heapsize|permsize|threadstacksize'


## Ubuntu
> java -XX:+PrintFlagsFinal -version | grep -iE 'HeapSize|PermSize|ThreadStackSi


***

#java visual vm
> {JAVA_HOME}/jdk/bin/jvisualvm.exe

https://visualvm.java.net/gettingstarted.html?Java_VisualVM