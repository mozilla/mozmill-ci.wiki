If you encounter issues, try checking the [log files](Log Files), and connecting to the affected node(s) via [VNC](https://en.wikipedia.org/wiki/Virtual_Network_Computing) to see if there's anything suspicious. Check the [environments](Environments) for details of where to find these. If you need more help you can [contact the team](Contact).

## Common Issues

* **Server is not responding** - It may be that the Jenkins process has crashed. You can [SSH](https://en.wikipedia.org/wiki/Secure_Shell) into the appropriate [environment](Environments), start a [screen](http://www.gnu.org/software/screen/) session, [select the appropriate window](http://aperiodic.net/screen/commands:select), and run `./start.sh` to restart Jenkins.

* **Failed to download build** - If the build fails to download it may be because the binary is not yet available at the time the build is triggered. If so, retriggering the build is usually enough to get it running again. If the problem persists, [contact one of team members](Contact).

* **OS or application popups** - These can sometimes disrupt the tests. If you connect to a node and see any dialogs present please file an [infrastructure bug](https://bugzilla.mozilla.org/enter_bug.cgi?product=Mozilla%20QA&component=Infrastructure) with a screenshot. After this, you can try dismissing the popup and running the tests again.

* **Software failure** - If Java/Python or similar is causing issues you may want to first try restarting the Jenkins slave software. If that doesn't help you could try restarting the node, however this should be a last resort.