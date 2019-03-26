# Contributing to Bitcart
There are many ways to contribute to the Bitcart project:
* logging bugs
* submitting pull requests
* reporting issues
* creating suggestions

After cloning and setting up environment, check out the [issues list](https://github.com/MrNaif2018/bitcart/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue). Issues labeled [`help wanted`](https://github.com/MrNaif2018/bitcart/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22) are good issues to submit a PR for. Issues labeled [`good first issue`](https://github.com/MrNaif2018/bitcart/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) are great candidates to pick up if you are in the code for the first time. If you are contributing significant changes, please discuss with the assignee of the issue first before starting to work on the issue.

## Setting up development environment

If you want to understand how Bitcart works or want to debug an issue, you'll want to get the source, and set up dependencies.

### Getting the sources

First, fork the Bitcart repository so that you can make a pull request. Then, clone your fork locally:

```
git clone https://github.com/<<<your-github-account>>>/bitcart.git
```

Occassionally you will want to merge changes in the upstream repository (the official code repo) with your fork.

```
cd bitcart
git checkout master
git pull https://github.com/MrNaif2018/bitcart.git master
```

Manage any merge conflicts, commit them, and then commit them to your fork.

### Development Prerequisites

You'll need the following tools to develop Bitcart locally:

- [Git](https://git-scm.com)
- [Python](https://www.python.org/downloads/release/python-372/), at least version 3.6 (version 2 is __*not*__ supported)
- [Pip](https://pip.readthedocs.io/en/stable/installing/), with setuptools and wheel installed
- [VirtualEnv](https://virtualenv.pypa.io/en/latest/installation/), not required, but recommended for development

To install all of the following on linux, run:

```
sudo apt install python3 python3-dev python3-pip git
sudo pip3 install setuptools wheel
```

### Setting up python development environment

It is recommended to work with a virtualenv, repository's .gitignore assumes that your virtual environment is named
env, try to don't change it's name to don't add new files to .gitignore.


From a terminal, where you have cloned the `bitcart` repository, execute the following command to create the virtual
environment and activate it(may differ on different platforms):

```bash
virtualenv env
source env/bin/activate
```

Now, install python dependencies:

```
pip3 install -r requirements.txt
```

As you will be developing, it is useful to install debug toolbar too to profile your code in browser.

```
pip3 install -r requirements.dev.txt
```

Make sure to install the infrastructure parts of Bitcart, refer to [Manual Installation Instuctions](https://bitcart.readthedocs.io/en/latest/installation.html#manual) from the installing infrastructure step.

After you have completed manual installation from that step and can run the server, you can start development.

👉 **Tip!** When developing, it is recommend to turn the debug on(debug toolbar will be enabled automatically).
To do that, either edit DEBUG=True in your .env file, or set an environment variable DEBUG to true.
After that, restart the server to apply changes to configuration.

### Run

To test the changes you will need to run the server with applying changes to db if any.

```bash
python3 manage.py makemigrations
python3 manage.py makemigrations gui
python3 manage.py migrate
python3 manage.py runserver
```

### Debugging
Bitcart is a django application, so all django debugging  tools will apply, in most cases, you can use debugger
from your code editor, for example, VS Code.

### Linting
We use [pylint](https://pylint.readthedocs.io/en/stable/) for linting our sources. You can run pylint across the from a terminal or command prompt. Or, if with VS Code, it will usually be running checks automatically.

## Work Branches
Even if you have push rights on the MrNaif2018/bitcart repository, you should create a personal fork and create feature branches there when you need them. This keeps the main repository clean and your personal workflow cruft out of sight.

## Pull Requests
To enable us to quickly review and accept your pull requests, always create one pull request per issue and [link the issue in the pull request](https://github.com/blog/957-introducing-issue-mentions). Never merge multiple requests in one unless they have the same root cause. Be sure to follow our [[Coding Guidelines|Coding-Guidelines]] and keep code changes as small as possible. Avoid pure formatting changes to code that has not been modified otherwise. Pull requests should contain tests whenever possible.

### Where to Contribute
Check out the [full issues list](https://github.com/MrNaif2018/bitcart/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue) for a list of all potential areas for contributions. Note that just because an issue exists in the repository does not mean we will accept a contribution to the core editor for it. There are several reasons we may not accept a pull request like:

* Performance - One of Bitcart's core values is to deliver a *fast* merchants platform, that means it should perform well in both real and perceived performance.
* User experience - Since we want to deliver a good product to end users, the UX should feel lightweight as well and not be cluttered. Most changes to the UI should go through the issue owner and/or the UX team.
* Architectural - The team and/or feature owner needs to agree with any architectural impact a change may make. 

To improve the chances to get a pull request merged you should select an issue that is labelled with the [`help-wanted`](https://github.com/MrNaif2018/bitcart/issues?q=is%3Aopen+is%3Aissue+label%3A%22help+wanted%22) or [`bug`](https://github.com/MrNaif2018/bitcart/issues?q=is%3Aopen+is%3Aissue+label%3A%22bug%22) labels. If the issue you want to work on is not labelled with `help-wanted` or `bug`, you can start a conversation with the issue owner asking whether an external contribution will be considered.

To avoid multiple pull requests resolving the same issue, let others know you are working on it by saying so in a comment.

## Packaging
Bitcart can be packaged for all the platforms docker supports, and for all the platforms python supports.

For packaging we usually use docker images, refer to [Docker packaging repository](https://github.com/MrNaif2018/bitcart-docker) for more details.

## Suggestions
We're also interested in your feedback for the future of Bitcart. You can submit a suggestion or feature request through the issue tracker. To make this process more effective, we're asking that these include more information to help define them more clearly.


## Discussion Etiquette

In order to keep the conversation clear and transparent, please limit discussion to English and keep things on topic with the issue. Be considerate to others and try to be courteous and professional at all times.
