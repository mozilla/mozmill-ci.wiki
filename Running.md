Once Mozmill CI has been [[set-up|Installation]] you will be ready to start Jenkins, and all the necessary commands. The following sections explain the necessary steps.

## Create the screen session
Given that multiple commands have to be executed and that those run in parallel, we propose that you make use of _screen_. If you followed the [[installation instructions|Installation]], it is already set-up.

To create a screen session with all the necessary virtual windows setup, you want to run the following command in the terminal: `screen -c .screenrc`.

When you want to leave screen, you can press `ctrl-a d`. This will keep screen running in the background until you reconnect with `screen -x`. To completely stop screen you have to close each virtual window first by running `exit`, or pressing `ctrl-a k`.

## Setting up the environment
Mozmill CI runs in different [[environments|Environments]], which include staging and production by default. Make sure to select the correct one before starting Jenkins.

In case of active development you might want to skip this section because you are on the [master branch](https://github.com/mozilla/mozmill-ci/tree/master) already, and there is no need to switch the branch.

### Staging
Before code and configuration changes are getting pushed to our production system, those have to be verified on staging first. Therefore we have a dedicated [[staging system|Environments#staging-instance]] running.

Follow the commands below to setup the code for staging. Best you execute those commands in the window with the name _bash_.

```bash
git checkout staging
git reset --hard && git pull origin staging && patch -p1 <config/staging/jenkins.patch
```

In case of updates on the staging branch, the latest code can be pulled by running the last command from above again.

### Production
If all the code and configuration changes have been proven to work, those are made active for the production system. There is a dedicated [[production system|Environments#production-instance]] running.

Follow the commands below to setup the code for production. Best you execute those commands in the window with the name _bash_.

```bash
git checkout production
git reset --hard && git pull origin production && patch -p1 <config/production/jenkins.patch
```

In case of updates on the production branch, the latest code can be pulled by running the last command from above again.

## Starting Jenkins
Now with the correct environment set-up, Jenkins itself can be started. For that we recommend you switch to the virtual window called _jenkins_ first. Then execute the command: `./start.py`.

Once started the Jenkins dashboard can be reached by pointing your browser at http://%hostname%:8080/, e.g. if you run it locally it will be [http://localhost:8080/](http://localhost:8080/). It will be ready when you see "Jenkins is fully up and running" in the console output.

Please note that Jenkins will be downloaded if the required version is not present locally. This will also happen when we update Jenkins to a newer release.

If it is the first time you've started Jenkins, or your workspaces have recently been deleted, you will need to run some admin jobs to finish up the initialization phase. Therefore open e.g. http://localhost:8080/view/+admin/ and schedule builds of the following jobs *in order* by clicking the clock icon in the last column.

1. get_mozmill-environments
2. get_mozmill-tests

Please note to *not* build the trigger-ondemand job!

Now Jenkins is ready to process the first builds.

## Starting Mozilla Pulse listeners
If you want to receive messages from [Mozilla Pulse](https://pulse.mozilla.org/) about new Firefox builds available on ftp.mozilla.org, you will have to connect the individual Pulse listeners. 

To connect a listener, the _pulse.py_ script has to be used. It requires an argument to a configuration file, which describes the builds to listen for. Before this script can be executed, the Python environment for Jenkins, created during the installation steps, has to be activated. This can easily be done by running the command `source jenkins-env/bin/activate`.

Beside the listed configurations below, we propose that you create your own configuration file before starting the consumer, and set the wanted builds appropriately.

### Daily builds
Daily builds, or also known as nightly builds, are getting produced for Firefox Nightly, Aurora, and the currently supported ESR branches. Usually those builds are released once a day at different times.

To listen for those builds run the following command of the currently active environment. We propose to execute it in the virtual window with the name _daily_.

`./pulse config/%environment%/daily.json`

This script will run forever. You can stop it by pressing `Ctrl+c`.

### Release builds
Release builds are getting produced for Firefox Beta, the final Release, and the currently supported ESR branches. Usually those builds are released at [scheduled times](https://wiki.mozilla.org/RapidRelease/Calendar).

To listen for those builds run the following command of the currently active environment. We propose to execute it in the virtual window with the name _release_.

`./pulse config/%environment%/daily.release`

This script will run forever. You can stop it by pressing `Ctrl+c`.

### L10n builds
L10n builds are getting produced for Firefox Aurora, Beta, final releases, and the currently supported ESR branches. Given that nearly all localization related changes happen for Firefox Aurora, we focus our testing on those versions. New builds for a locale will appear about one hour after the localizer has landed the changes.

To listen for those builds run the following command of the currently active environment. We propose to execute it in the virtual window with the name _l10n_.

`./pulse config/%environment%/l10n.release`

This script will run forever. You can stop it by pressing `Ctrl+c`.

## Running on-demand tests
In case of tests, which are not getting triggered via [Mozilla Pulse](http://pulse.mozilla.org/), their execution has to be triggered manually. Therefore the on-demand jobs exist. Follow the steps below to get them started:

1. Open the +admin tab in your Jenkins instance: http://localhost:8080/view/+admin/
2. Find the 'trigger-ondemand' job and click the clock icon with tooltip 'Schedule a Build'
4. Upload your ondemand.cfg file (see examples in [/config/ondemand/](https://github.com/whimboo/mozmill-ci/tree/master/config/ondemand))
5. Click 'Back to Dashboard' link and open the @ondemand tab

If you see an ondemand_* testrun in the middle is blinking and the nodes on the left are not 'idle', your testrun is executing. The results should appear in your dashboard when complete.

## Running tests for builds of project branches
Beside the mozilla-central branch also project branches exists, which are used by developers for new feature integration work. You will be able to run tests for those builds by executing one of the 'project_*' jobs which can be found under the 'project' view. Keep in mind that you will have to enter the branch name, e.g. 'ux' for the UX branch.

## Uninterrupted Aurora update tests
After a Firefox release, the source code is merged from default -> aurora and from aurora -> beta. At this point the Aurora updates are temporarily disabled. In order for the Aurora update tests to continue, the channel must be changed from 'aurora' to 'auroratest'. You can do this by configuring the _mozilla-aurora_update_ job via the Jenkins web console and changing the default value for the `CHANNEL` parameter. Note that if a new release of Mozmill CI is made, the default will reset back to 'aurora'.
