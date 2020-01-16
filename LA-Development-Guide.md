* [Introduction](#introduction)
* [Install basic dependencies](#install-basic-dependencies)
* [Install sdkman](#install-sdkman)
* [Install maven](#install-maven)
* [Clone the ALA module you are interested in](#clone-the-ala-module-you-are-interested-in)
* [Install grails](#install-grails)
* [Basic build](#basic-build)
* [Install intellij or similar](#install-intellij-or-similar)
* [Import the ALA module in intellij](#import-the-ala-module-in-intellij)
* [Development data, databases, and dependencies](#development-data-databases-and-dependencies)

## Introduction

This is an unofficial Guide to setup and ALA development environment and start to contribute to ALA code base.

Disclaimer: Software forks and custom code changes are sometimes quite easy to do, but quite hard to maintain, even [for Google](https://www.theinquirer.net/inquirer/news/3084097/google-wants-to-unfork-android-back-to-the-linux-kernel). So we recommend to try to generalize your software customizations and send Pull Requests to ALA repositories, so your code can be useful to other LA nodes (and also maintained).

## Install basic dependencies

```bash
sudo apt install curl git openjdk-8-jdk
sudo update-java-alternatives -s java-1.8.0-openjdk-amd64
```

## Install sdkman

Install [sdkman](https://sdkman.io/install):

```bash
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
sdk version
```

## Install maven

Some ALA modules are build with maven (like `biocache-store`):

```bash
sudo apt install maven
```

## Clone the ALA module you are interested in

```bash
git clone https://github.com/AtlasOfLivingAustralia/ala-bie.git
cd ala-bie
```

## Install grails

Install the grails version that uses the ALA module you are interesed in:

```bash
grep grailsVersion gradle.properties
# In our cloned module ala-bie shows nowadays grailsVersion=3.2.11 so:

sdk install grails 3.2.11
```

## Basic build

Let's do a basic build to download dependencies and test the repository building before modify any code:

```bash
# in ala-bie
./gradlew build
Downloading https://services.gradle.org/distributions/gradle-3.4.1-all.zip
(...)
Finished Precompiling Assets
:compileWebappGroovyPages NO-SOURCE
:compileGroovyPages
:bootRepackage
:assemble
:processTestResources NO-SOURCE
:testClasses UP-TO-DATE
:test NO-SOURCE
:check UP-TO-DATE
:build

BUILD SUCCESSFUL

Total time: 10 mins 0.015 secs
```

The war should be in:

```bash
ls build/libs/
ala-bie-1.4.20.war  ala-bie-1.4.20.war.original
```

## Install intellij or similar

[Following some tutorial](https://itsfoss.com/install-intellij-ubuntu-linux/), install an IDE like intellij:

```bash
sudo snap install intellij-idea-community --classic
```

Run Intellij from Activities and choose



## Import the ALA module in intellij

Select "Import project" in main Intellij dialog:
![Import project](/AtlasOfLivingAustralia/documentation/wiki/img/intellij-import.png)

In your project structure select `build.grandle` file:
![Import project](/AtlasOfLivingAustralia/documentation/wiki/img/intellij-build-gradle.png)

Intellij will index, compile and build the code.

![Import project](/AtlasOfLivingAustralia/documentation/wiki/img/intellij-build.png)

## Development data, databases, and dependencies

TODO
