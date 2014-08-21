# Which Linux distro to use?

Petuum has been tested on **64-bit Ubuntu Desktop 14.04 and 12.04** (available at: http://www.ubuntu.com/download/desktop). The instructions on this guide assume a fresh installation of either Ubuntu 14.04 or 12.04.

We have also successfully tested Petuum on some versions of RedHat and CentOS. However, the commands provided in this manual for installing dependencies are specific to 64-bit Ubuntu Desktop 14.04 and 12.04. They do not apply to RedHat/CentOS; you will need to know how to install them yourself.

**Note:** Server versions of Ubuntu may require additional packages above those listed here, depending on your configuration.

# Obtaining Petuum

You can download Petuum as a zip file from GitHub: navigate to http://github.com/sailinglab/petuum, and click on the “Download Zip” link on the right (or use `wget` to download it on Linux).

Alternatively, you can install `git` and clone the Petuum repository from GitHub. You will need to set up a GitHub account and upload a public SSH key. Once done, enter the following commands to install `git` and clone the Petuum repository into the current directory:

```
sudo apt-get update
sudo apt-get install git
git clone git@github.com:sailinglab/petuum.git
```

# Necessary packages
Petuum requires the following packages:
* `g++` version 4.8 (`clang` is known to work, but we do not officially support it)
* `autoconf` version 2.68
* `libtool`
* `uuid-dev` (libuuid)
* `openssh-server`
* `cmake`
* `libopenmpi-dev`
* `openmpi-bin`
* `libssl-dev`

We provide commands for installing these packages on 64-bit Ubuntu Desktop 14.04 and 12.04:

## Ubuntu 14.04

All packages can be easily installed through `apt-get`:

```
sudo apt-get update
sudo apt-get install g++ autoconf libtool uuid-dev openssh-server cmake libopenmpi-dev openmpi-bin libssl-dev
```

## Ubuntu 12.04

Ubuntu 12.04's default package repository does not have `g++` 4.8, so you will need to add an external repository to install it:

```
sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt-get update
sudo apt-get install gcc-4.8 g++-4.8
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.8 50
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-4.8 50
```

Once you have installed `g++` 4.8, you can install the remaining packages the same way as Ubuntu 14.04:

```
sudo apt-get update
sudo apt-get install autoconf libtool uuid-dev openssh-server cmake libopenmpi-dev openmpi-bin libssl-dev
```

# Compiling Petuum

You’re now ready to compile Petuum. This requires a working internet connection, as our make system will download additional dependencies. In the Petuum root directory, just type

```
make
```

This process will take between 5-30 minutes, depending on your machine and the speed of your internet connection. We’ll explain how to compile and run Petuum’s built-in apps later in this manual, as well as how to write your own applications.

**Note:** If the build process fails for any reason (e.g. your internet connection goes down while the make system is downloading dependencies), we recommend performing a full-clean of Petuum and all downloaded dependencies via `make distclean`, before you attempt to recompile with `make`. Note that the usual `make clean` only deletes the Petuum libraries, but not the dependencies (so if the dependencies are corrupt, `make` will still fail).

# Very important: Setting up password-less SSH authentication

Petuum uses `ssh` (and `mpirun`, which invokes `ssh`) to coordinate tasks on different machines, **even if you are only using a single machine**. This requires password-less key-based authentication on all machines you are going to use (Petuum will fail if a password prompt appears).

If you don't already have an SSH key, generate one via

```
ssh-keygen
```

You'll then need to add your public key to each machine, by appending your public key file `~/.ssh/id_rsa.pub` to `~/.ssh/authorized_keys` on each machine. If your home directory is on a shared filesystem visible to all machines, then simply run

```
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
```

If the machines do not have a shared filesystem, you need to upload your public key to each machine, and the append it as described above.

**Note:** Password-less authentication can fail if `~/.ssh/authorized_keys` does not have the correct permissions. To fix this, run `chmod 600 ~/.ssh/authorized_keys`.

# Shared directories

**We highly recommend using Petuum in an cluster environment with a shared filesystem** (e.g. shared home directories). Provided all machines are identically configured and have the necessary packages/libraries, you only need to compile Petuum (and any apps you want to use) once, from one machine. The Petuum ML applications are all designed to work in this environment, as long as the input data and configuration files are also available through the shared filesystem.

If your cluster doesn't have shared directories, you can still use Petuum, but you'll need to take the following extra steps:

1. **Ensure all machines are identically configured:** they must be running the same Linux distro (with the same machine architecture, e.g. x86_64), and the packages described earlier must be installed on every machine. The machines need not have exactly identical hardware, but the Linux software environment must be the same. **Petuum will fail if you have different versions of `gcc` or the needed software packages across different machines.**
2. You need to copy or `git clone` Petuum onto every machine, **at exactly the same path** (e.g. /home/username/petuum). **You must compile Petuum and the Petuum apps separately on each machine.**
3. When running Petuum apps, the input data and configuration files must be present on every machine, **at exactly the same path**

# Network ports to open
If you have a firewall, you must open these ports on all machines:
* SSH port: 22
* Petuum apps: 9999 and 10000 by default (you can change these)

# Cloud compute support
Petuum should run in any Linux-based cloud environment that supports SSH; we recommend using 64-bit Ubuntu 14.04. If you wish to run Petuum on Amazon EC2, we recommend using the official 64-bit Ubuntu 14.04 Amazon Machine Images provided by Canonical: http://cloud-images.ubuntu.com/releases/14.04/release/.

If you're using Red Hat Enterprise Linux or CentOS on Google Compute Engine, you need to turn off the `iptables` firewall (which is on by default), or configure it to allow traffic through ports 9999 and 10000 (or whatever ports you intend to use). See https://developers.google.com/compute/docs/troubleshooting#knownissues for more info.
