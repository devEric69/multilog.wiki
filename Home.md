[You can read here, an overview of the features \ modifications in this fork compared to the original one.](https://github.com/devEric69/multilog/blob/master/multilog_doc/overwiew.htm)

Here are some screenshots that illustrate the major features:

• IPC (Inter Processes Calls):

 
• the text log is also "thread safe", and separates the descrition of SQL Exceptions from the others, each group in its own text file.

• added possibility, to see the reasons for each logging: such a log line was added for [lxDebug, lwInfo] reasons; such another line was written for [lwError, lwIPC] reasons; the last one is a simple [lwWarning]; etc.
 


