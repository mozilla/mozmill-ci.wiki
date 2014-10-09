The following steps will guide you through the setup process of Mozmill CI.

## Prerequisites
Before you can install Mozmill CI make sure the following applications and tools are installed:
* [Python 2.7](http://www.python.org/getit/)
* Python header files (only necessary for Linux, e.g. on Ubuntu the [python-dev](http://packages.ubuntu.com/search?keywords=python-dev) package)
* [Git](http://git-scm.com/downloads)

## Installation
There is no installation package available for Mozmill CI. So you will have to use Git to get a copy of all the files. This can be done from within a terminal window by executing the following command:

```bash
git clone git://github.com/mozilla/mozmill-ci.git mozmill-ci
cd mozmill-ci
```

It will create a new sub directory called `mozmill-ci` with all the files contained. If you want a different name for the folder, change the last argument to the above command.

Now you are ready to run the `./setup.sh` script, which creates a new [virtual environment](https://virtualenv.pypa.io/en/latest/) for Python under `jenkins-env`, and automatically installs all the necessary packages and their dependencies via [PyPI](http://pypi.python.org/).
