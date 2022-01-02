# # # Setup Jenkins Server:

* EC2 instance with Linux 
* Java installation
* Start Jenkings 
* Access to Web interface and port is 8080
==================================================================================================
## Useful commands Commands
* sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo
* sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io.key
* yum install epel-release # repository that provides 'daemonize'
* sudo amazon-linux-extras install epel
* jave -version
* jave --versio
* sudo amazon-linux-extras install java-openjdk11
* yum install jenkins
* service jenkins status
* service jenkins stop
* service jenkins start
* service jenkins status
* cat /var/lib/jenkins/secrets/initialAdminPassword

==================================================================
# Integrate GitHub with Jenkins
* Install Git on Jenkins Instance 
                _ yum install git _
* Install Github plugin on Jenkins GUI 
                _ go to manage-jenkins and manage-plugins, find github plugin and install them_
* Configure Git on Jenkins GUI
                _go to manage-jenkins_global tool cofiguration
give path to git and then add the url of git repository .....
===============================================================

# Integration of Maven with Jenkins
* Setup maven on jenkins server

* setup env variables
* * JAVE_HOME; M2; M2_HOME 
## In the .bash_profile

**M2_HOME=/opt/maven**
**M2=/opt/maven/bin**
**JAVA_HOME=/usr/lib/jvm/java-11-openjdk-11.0.13.0.8-1.amzn2.0.3.x86_64**

PATH=$PATH:$HOME/bin:**$M2_HOME:$M2_HOME:$M2**



* install maven plugin
same like git

* configure maven and java





