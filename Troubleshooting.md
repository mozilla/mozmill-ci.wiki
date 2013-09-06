If you encounter issues, try checking the [log files](Log Files), and connecting to the affected node(s) via [VNC](https://en.wikipedia.org/wiki/Virtual_Network_Computing) to see if there's anything suspicious. Check the [environments](Environments) for details of where to find these. If you need more help you can find us in [#automation on irc.mozilla.org](https://www.mibbit.com/?url=irc%3A%2F%2Firc.mozilla.org%2F%23automation) or send a message to our [mailing list](https://mail.mozilla.org/listinfo/mozmill-ci)

## Common Issues

* **OS or application popups** - These can sometimes disrupt the tests. If you connect to a node and see any dialogs present please file an [infrastructure bug](https://bugzilla.mozilla.org/enter_bug.cgi?product=Mozilla%20QA&component=Infrastructure) with a screenshot. After this, you can try dismissing the popup and running the tests again.

* **Software failure** - If Java/Python or similar is causing issues you may want to first try restarting the Jenkins slave software. If that doesn't help you could try restarting the node, however this should be a last resort.