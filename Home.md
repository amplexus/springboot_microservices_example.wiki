# About

This was my attempt to approximate a cheap / simple continuous delivery pipeline for a web services app. The delivery pipeline combines automated deployment / provisioning with approvals / promotion into various environments via Jenkins support for same.

Realistically, I think this approach will only be applicable in DEV environments. A more Nexus-oriented approvals / promotion model is needed for TEST and PROD environments, as Jenkins (and Bamboo) support for approvals are quite immature and can be circumvented too easily.

But the above notwithstanding, this is a working (if somewhat crude) demonstration of a continuous delivery pipeline.

Jenkins server: http://jenkins.craigiebabe.net/

Jenkins users:
* system_tester/system_tester (responsible for approving deployment into SQI)
* uat_tester/uat_tester (responsible for approving deployment into UAT)
* svt_tester/svt_tester  (responsible for approving deployment into SVT)

The demo app is my half-baked attempt at a Microservices “hello world” and can be found here: https://github.com/amplexus/springboot_microservices_example/

There are two types of build - Normal Build and Release Build.

## Normal Build

The normal build process is what happens when you just want quick feedback from unit testing.
To do this, you would trigger a build of the SpringBoot Microservices Demo-Basic Build And Unit Test job either by checking in a code change or clicking on the job’s build button   

## Release Build

This requires approvals to deploy into various environments (SQI / UAT / SVT), and deployment will involve uploading the packages to Nexus, instantiating VMs and running integration / performance test suites.

The process is:

1. Developer or release engineer (releng user) bumps the application version number in the relevant gradle.properties (equivalent to a maven’s build.properties) file (I probably could have automated this as part of the release process below, but never got round to it). If you don’t bump the version, then step #2 below will fail when it tries to upload to nexus and the files will already exist there
    1. git clone https://github.com/amplexus/springboot_microservices_example.git
    1. cd springboot_microservices_example/customer
    1. vi gradle.properties # Bump the minor version number (customerVersion)
    1. git add gradle.properties
    1. git commit -m “bump version”
    1. git push origin master
2. Developer or Release Engineer (releng user) Trigger a release build via the Basic Build And Unit Test job’s Release link, which does the following:
    1. Compiles the code (gradle build)
    1. Runs unit tests (gradle test)
    1. Generates JavaDocs (gradle javadoc)
    1. Generates code coverage reports (gradle jacocoTestReport)
    1. Uploads the build artefacts to Nexus
    1. Automatically triggers the Deploy To Dev job (see #2 below)
3. The Deploy To Dev job does the following:
    1. Launches a DEV VM using Google Cloud Engine and Vagrant
    1. Pulls the build artefacts down from Nexus
    1. Deploys the  build artefacts on the DEV VM
    1. Launches the Dev Integration Test job
4.	The Dev Integration Test job simply runs the integration test suite (gradle devIntegrationTest) against the DEV VM
5.	To continue progression from DEV to SQI, an SQI tester (system_tester user) must “approve” the promotion to SQI, and this is done by going to the Basic Build And Unit Test job’s promotion panel, and clicking “Manual approval” button, which will then trigger the Deploy To SQI job
6.	The Deploy To SQI job is similar to the Deploy To Dev job, in that it launches an SQI VM, pulls the artefacts down from Nexus, deploys and launches the SQI Integration Test job
7.	The SQI Integration Test job is similar to the Dev Integration Test job, except it runs the integration tests against the SQI VM
8.	To continue progression from SQI to UAT, you follow a similar process to #4 above, except that the UAT tester (uat_tester user) must approve the promote to SQI
9.	The same for promotion from UAT to SVT (svt_tester user)
10.	The SVT Performance Test job is a little different to the other test jobs, in that it kicks off a suite of JMeter performance tests. But is otherwise the same.

The whole process is visualised in Jenkins’ Pipeline View.

**IMPORTANT**: There is a bug in Jenkins (or more likely the Jenkins promotion module) whereby the “If the build is a release build” checkbox is unset whenever you go to the build configuration page. You need to be careful not to click the save / apply buttons, or if you do, then you need to re-check the “If the build is a release build” checkboxes inside *all* the “Promotion process” panels.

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