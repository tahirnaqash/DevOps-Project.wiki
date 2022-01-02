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
* Install Github plugin on Jenkins GUI 
* Configure Git on Jenkins GUI
===============================================================




