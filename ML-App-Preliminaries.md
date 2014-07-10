# Make sure password-less SSH is set up correctly

This is the most common issue people have when running Petuum. Please read!

**You must be able to `ssh` into all machines without a password - even if you are only using your local machine.** The Petuum apps will fail in unexpected ways if password-less `ssh` is not working. When this happens, you will not see any error output stating that this is the problem!

**Hence, you will save yourself a lot of trouble by taking the time to ensure password-less `ssh` actually works, before you attempt to run the Petuum apps.** For example, if you are going to run Petuum on your local machine, make sure that `ssh 127.0.0.1` logs you in without asking for a password. See [[Installing Petuum|Installation]] for instructions on how to do this.

# Parameter Server configuration files

Many Petuum ML applications require Parameter Server configuration files, in the following format:

```
0 ip_address_0 10000
1 ip_address_0 9999
1000 ip_address_1 9999
2000 ip_address_2 9999
3000 ip_address_3 9999
...
```

You can give your configuration file whatever filename you want (you will pass the filename as an argument to the ML app). The placeholders `ip_address_0`, `ip_address_1`, etc. are the IP addresses of each machine you want to use. If you only know the hostname of the machine, for example `work-machine-1.mycluster.com`, use `host` to get the actual IP (the hostname will not work):

```
host work-machine-1.mycluster.com
```

Each line in the server configuration file format specifies an ID (0, 1, 1000, 2000, etc.), the IP address of the machine assigned to that ID, and a port number (9999 or 10000). Every machine is assigned to one ID and one port, except for the first machine, which is assigned two IDs and two ports because it has a special role.

## What if I want to run the ML apps on just my local machine?

Simply create this localhost configuration file:

```
0 127.0.0.1 9999
1 127.0.0.1 10000
```

## Caution - Please Read!

**You cannot `crtl-c` to terminate a Parameter Server app**, because they are invoked in the background via `ssh`. Each PS app comes with a kill script for this purpose; please see the individual app sections in this manual for instructions.

If you want to simultaneously run two Petuum apps on the same machines, make sure you give them separate Parameter Server configuration files with different ports. **The apps cannot share the same ports!**

If you cannot run an app - especially if you see error messages with “Check failure stack trace” - the cause is probably another running (or hung) Petuum app using the same ports. In that case, you should use the offending app's kill script to terminate it.
