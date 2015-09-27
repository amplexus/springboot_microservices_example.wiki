# About

This project demonstrates continuous integration and deployment automation concepts with a simple microservices application.

# Setup
## Google Cloud Engine
### Create Cloud Engine Account
Signup for a free trial via https://cloud.google.com/compute/
### Install Google Cloud Tools On Your PC
    # export CLOUD_SDK_REPO=cloud-sdk-`lsb_release -c -s`
    # echo "deb http://packages.cloud.google.com/apt $CLOUD_SDK_REPO main" | sudo tee /etc/apt/sources.list.d/google-cloud-sdk.list
    # curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
    # sudo apt-get update && sudo apt-get install google-cloud-sdk
    # gcloud auth login
### Create Centos VM For Running Jenkins
    # gcloud compute instances create "jenkins-vm" --zone "us-central1-a" --machine-type "g1-small" --image ubuntu-14-10 --network default --tags http-server https-server
## Setup Jenkins VM
### Install Java 8
    # yum install java-1.8.0-openjdk
### Install Gradle
    # gradle_version=2.3
    # wget -N http://services.gradle.org/distributions/gradle-${gradle_version}-all.zip
    # sudo unzip -foq gradle-${gradle_version}-all.zip -d /opt/gradle
    # sudo ln -sfn gradle-${gradle_version} /opt/gradle/latest
    # sudo printf "export GRADLE_HOME=/opt/gradle/latest\nexport PATH=\$PATH:\$GRADLE_HOME/bin" > /etc/profile.d/gradle.sh
### Install Vagrant
    # wget https://dl.bintray.com/mitchellh/vagrant/vagrant_1.7.4_x86_64.rpm
    # sudo rpm -i vagrant_1.7.4_x86_64.rpm
    # vagrant plugin install vagrant-google
    # vagrant box add gce https://github.com/mitchellh/vagrant-google/raw/master/google.box
### Install Jenkins
    # yum install jenkins
### Install Jenkins Plugins
* Delivery Pipeline plugin: https://wiki.jenkins-ci.org/display/JENKINS/Delivery+Pipeline+Plugin
* Copy Artifact plugin: http://wiki.jenkins-ci.org/display/JENKINS/Copy+Artifact+Plugin
* Parameterised Trigger plugin: http://wiki.jenkins-ci.org/display/JENKINS/Copy+Artifact+Plugin
* Promoted Builds plugin: http://wiki.jenkins-ci.org/display/JENKINS/Promoted+Builds+Plugin
* Release plugin: https://wiki.jenkins-ci.org/display/JENKINS/Release+Plugin

### Create SSH Keys For Jenkins
    # sudo su - jenkins
    # ssh-keygen -t rsa

### Add the SSH key to GCE
* Go to console.developer.google.com: Compute -> Compute Engine -> Metadata section of the console, SSH Keys tab.
* Download your Google Cloud Engine service account JSON key from https://console.developer.google.com/ -> APIs & Auth -> Credentials -> <Your Service Account> -> Generate New JSON Key
* Put the JSON file in a secure location - e.g. ~/.ssh/gce_service_account.json - and chmod 600 it...

### Install Sonatype Nexus

#### Download

####  Install
    # unzip nexus-oss-2.11.4-01-bundle.zip
    # tar xvzf nexus-oss-2.11.4-01-bundle.tar.gz
    # sudo cp nexus-2.11.4-01-bundle.tar.gz /usr/local
    # cd /usr/local
    # sudo tar xvzf nexus-2.11.4-01-bundle.tar.gz
    # sudo ln -s nexus-2.11.4-01 nexus
#### Make A Service
    # sudo cp /usr/local/nexus/bin/nexus /etc/init.d
    # sudo chmod 755 /etc/init.d/nexus
    # sudo chown root /etc/init.d/nexus
    # sudo chkconfig --add /etc/init.d/nexus
    # sudo chkconfig --levels 345 /etc/init.d/nexus on
    # sudo service nexus start
Create a "ci" user who has permission to upload artifacts
Provide "ci" user credentials to Gradle build script so it can upload artifacts
### Setup GitHub Build Trigger Hooks
* Setup Github webhook per http://fourword.fourkitchens.com/article/trigger-jenkins-builds-pushing-github