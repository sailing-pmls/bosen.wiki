# Which Linux distro to use?

Petuum has been tested on **64-bit Ubuntu Desktop 14.04 and 12.04** (available at: http://www.ubuntu.com/download/desktop). The instructions on this guide assume a fresh installation of either Ubuntu 14.04 or 12.04.

We have also successfully tested Petuum on some versions of RedHat and CentOS. However, the commands provided in this manual for installing dependencies are specific to Ubuntu 14.04 and 12.04. They do not apply to RedHat/CentOS; you will need to know how to install them yourself.

# Obtaining Petuum

You can download Petuum as a zip file from GitHub: navigate to http://github.com/sailinglab/petuum, and click on the “Download Zip” link on the right.

Alternatively, you can install `git` and clone the Petuum repository from GitHub. You will need to set up a GitHub account and upload a public SSH key. Once done, enter the following commands:

```
sudo apt-get install git
git clone git@github.com:sailinglab/petuum.git
```

