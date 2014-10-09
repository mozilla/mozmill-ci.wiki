In case of problems when running Mozmill CI, there are log files created at several places. Those will help you to investigate and resolve the problem.

## Mozilla Pulse
In case of automatically triggered jobs via [Mozilla Pulse](https://pulse.mozilla.org/), the listener script creates a separate log file for each of the received messages. Those log files can be found on the file system under `%HOME%/log/`. To make it easier to find the appropriate log file, another directory level corresponding to the version of Firefox exists. 

## Jenkins
For problems and failures in Jenkins, the appropriate log locations for Jenkins have to be consulted.

### System Log
The main Jenkins log file can be accessed via the web dashboard by clicking 'Manage Jenkins' > 'System Log' > 'All Jenkins Logs'

### Node Logs
The log files for the individual nodes are available on the file system under `%HOME%/jenkins-master/logs/slaves/%NODE%/slave.log*`