IntelliJ sometimes fail to terminate the Play backend when you restart the sbt shell. If this happens you will not be able to start the backend again since the port (9000) will be taken.

The resolve this you manually need to find and kill the process using the port 9000. Run the following commands in the Terminal.

````
lsof -i :9000
````

This command will show something like

````
COMMAND   PID    USER   FD   TYPE            DEVICE SIZE/OFF NODE NAME
java    13008 mattias  327u  IPv6 0xa218d565a77ffa5      0t0  TCP *:cslistener (LISTEN)
````

Use the PID to kill the process 

````
kill -9 13008
````