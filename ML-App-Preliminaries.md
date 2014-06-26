# What apps does Petuum come with?
Petuum comes with several ready-to run applications:
Latent Dirichlet Allocation, a.k.a Topic Modeling
Least-squares Matrix Factorization, a.k.a Collaborative Filtering
LASSO Regression, Parameter Server version (for Big Data problems with many samples)
LASSO Regression, STRADS version (for Big Model, high-dimensional problems)
Deep Neural Network
Instructions on how to compile and run each application follow. First, we describe how to generate server configuration files for each app.
Creating Parameter Server configuration files
Most Petuum apps (except for LASSO STRADS version) use a common Parameter Server configuration file format:

0 ip_address_0 10000
1 ip_address_0 9999
1000 ip_address_1 9999
2000 ip_address_2 9999
3000 ip_address_3 9999
...

The placeholders ip_address_0, ip_address_1, etc. are the IP addresses of each machine you want to use. If you only know the hostname of the machine, for example work-machine-1.mycluster.com, use ‘host’ to get the actual IP:

host work-machine-1.mycluster.com

Each line in the server configuration file format specifies an ID (0, 1, 1000, 2000, etc.), the IP address of the machine assigned to that ID, and a port number (9999 or 10000). Every machine is assigned to one ID and one port, except for the first machine, which is assigned two IDs and two ports because it has a special role.
What if I want to run those apps on one machine?
Simply use the server configuration file at machinefiles/localserver, which looks like this:

0 127.0.0.1 9999
1 127.0.0.1 10000

A word of caution - please read this!
The Petuum apps that use the Parameter Server cannot be run on the same machines, unless you use server configuration files with different ports.

If you ever find that you cannot run an application - especially if you see error messages with a “Check failure stack trace” - the cause is likely another running (or hung) Petuum app that is using the same ports. You can forcibly kill other Petuum applications by using the scripts

scripts/kill_*.sh

For example, to kill all instances of Matrix Factorization, use

scripts/kill_matrixfact.sh <petuum_ps_hostfile>

Note that you cannot crtl-c to terminate a Parameter Server application, because they are invoked using background SSH commands. If you wish to terminate a running Parameter Server application, you must use its kill script.
