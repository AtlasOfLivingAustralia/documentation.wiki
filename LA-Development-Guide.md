* [Introduction](#introduction)
* [Install basic dependencies](#install-basic-dependencies)
* [Install sdkman](#install-sdkman)
* [Install maven](#install-maven)
* [Clone the ALA module you are interested in](#clone-the-ala-module-you-are-interested-in)
* [Install grails](#install-grails)
* [Basic build](#basic-build)
* [Install Intellij or similar](#install-intellij-or-similar)
* [Import the ALA module in Intellij](#import-the-ala-module-in-intellij)
* [Development configuration](#development-configuration)
* [Development databases](#development-databases)
* [Patching ALA](#patching-ala)
* [General ALA development/contribution recommendations](#general-ala-developmentcontribution-recommendations)
* [More information](#more-information)

## Introduction

This is an unofficial guide to setup and ALA development environment and start to contribute to ALA code base and adapt it to your node needs.

**Disclaimer**: Software forks and custom code changes are sometimes quite easy to do, but quite hard to maintain, even [for Google](https://www.androidpolice.com/2019/11/19/google-wants-android-to-use-regular-linux-kernel-potentially-improving-updates-and-security/). So we recommend to try to generalize your software customizations and send Pull Requests to ALA repositories, so your code can be useful to other LA nodes (and also maintained by all of us).

## Install basic dependencies

```bash
sudo apt install curl git openjdk-8-jdk
sudo update-java-alternatives -s java-1.8.0-openjdk-amd64
(you may need to do sudo apt-get install icedtea-8-plugin)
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

mvn --version
```

## Clone the ALA module you are interested in

In this guide we'll use `ala-bie` as sample:

```bash
git clone https://github.com/AtlasOfLivingAustralia/ala-bie.git
cd ala-bie
```

## Install grails

Install the grails version that uses the ALA module you are interested in:

```bash
grep grailsVersion gradle.properties
# Doing this in our cloned module ala-bie shows that nowadays grailsVersion=3.2.11 so:

sdk install grails 3.2.11

grails --version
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

## Install Intellij or similar

[Following some tutorial](https://itsfoss.com/install-intellij-ubuntu-linux/), install an IDE like intellij:

```bash
sudo snap install intellij-idea-community --classic
```
Run Intellij from Ubuntu "Activities" and choose default options, like suggested plugins.

## Import the ALA module in Intellij

In our example, as `ala-bie` is a grails project, check the Intellij documentation about [Creating Grails Application from Existing Code﻿](https://www.jetbrains.com/help/idea/creating-grails-application-from-existing-code.html).

For Maven projects, see IntelliJ documentation about [Importing Maven Project from Existing Code](https://www.jetbrains.com/help/idea/maven-importing.html). To begin, 'Open' a 'pom.xml' file.

Select "Import project" in main Intellij dialog:

![Import project](/AtlasOfLivingAustralia/documentation/wiki/img/intellij-import.png)

In your project structure select `build.gradle` file:

![Import project](/AtlasOfLivingAustralia/documentation/wiki/img/intellij-build-gradle.png)

Intellij will index, compile and build our code:

![intellij build](/AtlasOfLivingAustralia/documentation/wiki/img/intellij-build.png)

Now you can run your project (**select the Gradle Sidebar**):

![intellij build](/AtlasOfLivingAustralia/documentation/wiki/img/intellij-run.png)


So you can see in your console something like:

```
2020-01-16 13:05:41.745  INFO --- [           main] au.org.ala.bie.Application               : Started Application in 8.767 seconds (JVM running for 10.183)
Grails application running at http://localhost:8080 in environment: development
```

and some browser tab will open pointing to your running instance: http://localhost:8080 .

In many cases this will fail because we need some LA module configuration (similar to the one created by `ansible` in `/data/*/config/` and also access to some database (depending on the module).

Some LA modules don't require db connections (like `regions`, or `biocache-hub`) so we can point our development configuration to some production `biocache-service`, `spatial`, etc to do our development tests.

## Using local plugins

ALA uses grails plugins to allow customization and reusing of code. For instance:
- `ala-bie` uses in fact the `bie-plugin` among others
- `ala-hub` uses `biocache-hubs` and downloads-plugin
- etc

In our example, if we want to work also with a local `bie-plugin` with a local imported project `ala-bie`. we need to use the plugin inplace. For this, we do some modification like:
```
diff --git a/build.gradle b/build.gradle
index 3847636..39c4293 100644
--- a/build.gradle
+++ b/build.gradle
@@ -27,7 +27,7 @@ apply plugin:"asset-pipeline"
 apply from: 'https://raw.githubusercontent.com/AtlasOfLivingAustralia/travis-build-configuration/master/travis_grails_publish.gradle'
 
 // Set to true it needed only for development
-boolean inplace = false
+boolean inplace = true
 
 if (inplace) {
     grails {
@@ -72,7 +72,7 @@ dependencies {
         exclude group: 'javax.servlet', module: 'servlet-api'
     }
 
-    compile (group: 'au.org.ala.plugins.grails', name: 'bie-plugin', version: '1.4.27', changing: true)
+    // compile (group: 'au.org.ala.plugins.grails', name: 'bie-plugin', version: '1.4.27', changing: true)
     compile (group: 'au.org.ala.plugins.grails', name: 'name-explorer-plugin', version: '1.0')
     compile (group: 'au.org.ala', name: 'ala-name-matching', version: '3.4') {
         exclude group: 'org.apache.bval', module: 'org.apache.bval.bundle'
diff --git a/settings.gradle b/settings.gradle
index 9a026b8..dec9780 100644
--- a/settings.gradle
+++ b/settings.gradle
@@ -1,8 +1,8 @@
 rootProject.name='ala-bie'
 
-boolean inplace = false
+boolean inplace = true
 
 if (inplace) {
     include ':bie-plugin'
     project(':bie-plugin').projectDir = new File(settingsDir,'../bie-plugin')
-}
\ No newline at end of file
+}
``` 
notice that this gets the `../bin-plugin` from your filesystem.

Similar with `ala-hub`:
``` 
diff --git a/build.gradle b/build.gradle
index 91de4bb..01defb5 100644
--- a/build.gradle
+++ b/build.gradle
@@ -48,7 +48,7 @@ bootRepackage {
 // Inplace plugin config
 
 // Set to true it needed only for development
-boolean inplace = false
+boolean inplace = true
 
 if (inplace) {
     grails {
diff --git a/settings.gradle b/settings.gradle
index cf17166..d114e08 100644
--- a/settings.gradle
+++ b/settings.gradle
@@ -2,7 +2,7 @@ rootProject.name='ala-hub'
 
 // Inplace plugin config
 // Set to true it needed only for development
-boolean inplace = false
+boolean inplace = true
 
 if (inplace) {
     include ':biocache-hubs'
``` 

## Development configuration

As we mentioned previously your LA module will look to `/data` for configuration properties like in production. So we need to generate some configuration.

A fast way to generate many of these configurations is to use `ansible`, locally with the help of the LA `ansible` generator and:

https://github.com/living-atlases/la-data-generator

Later, you'll have to setup where grails will run, with some variable like:
```
grails.serverURL=http://localhost:8080/
```
for instance.

## Development databases

You need some local database (`mysql`, `postgresql`, `mongo`, etc) to run your LA module correctly in local, but exists other options like to have some VM, vagrant or docker environment. Also you can tunnel you db connections via ssh.

Some ALA modules are using docker to get a development database easily, for instance:

- https://github.com/AtlasOfLivingAustralia/spatial-service#running-it-locally
- https://github.com/AtlasOfLivingAustralia/image-service#running-it-locally

Other option if you have a test LA environment you can use their database. For this you can tune your `mysql` connections (for instance) via `ssh`:

```bash
ssh -L 33060:127.0.0.1:3306 ubuntu@your_la_demo -N -f
```

and setup that port in your development configuration:

```
dataSource.url=jdbc\:mysql\://localhost:33060/specieslists?autoReconnect=true&connectTimeout=0&useUnicode=true&characterEncoding=UTF-8
```
Don't forget to match your mysql user & password with those configured in your LA test environment.

You can use this also to tunnel `solr` and `cassandra` connections.

## Patching ALA

Following our example, imagine that we want to patch the "Online Resources" section in the main page of each specie in `bie` service:

![ALA resources](/AtlasOfLivingAustralia/documentation/wiki/img/patch-bie-online-resources-orig.png)

this is generated by: https://github.com/AtlasOfLivingAustralia/ala-bie/blob/master/grails-app/views/species/_onlineResources.gsp and nowadays has this ALA url hardcoded:
```
<li><a href="https://biocache.ala.org.au/occurrences/search?taxa=${tc?.taxonConcept?.nameString?.replace(" ","%20")}">ALA occurrences</a></li>
```
You can simply edit this URL in your `ala-bie` fork, put your biocache url instead:
```
<li><a href="https://biocache.la.site/occurrences/search?taxa=${tc?.taxonConcept?.nameString?.replace(" ","%20")}">Wakanda occurrences</a></li>
```
generate a new war, and deploy your custom war to your `bie` server.

This is the faster way to do it (in short term), but has several inconveniences:
- You have to maintain this little change over time, that is, the next time you want to update the `bie` service, you should update your fork and merge these kind of small changes with new ALA upstream code.
- Other LA portals need to do the same effort. Identify where the code is, modify it, generate a new war, etcetera. A waste of time if some other portal had solved this already.
- Also, it's easy to lose this change over time or to discorauge you to update your ALA software because of these customizations.

> No problem should ever have to be solved twice.
*Eric S. Raymond, 2001*

The prefered way to do this is to create a general patch (not specific to any national node) and send a Pull Request to the `ala-bie` ALA repository, so others nodes can get this fix in the future.

This is what [@angelicalleite](https://github.com/angelicalleite) did [in this PR](https://github.com/AtlasOfLivingAustralia/ala-bie/pull/51/files). Thanks indeed!

You can have a more detailed explaniation of how to create a Pull Request in [this howto](https://opensource.com/article/19/7/create-pull-request-github).

### Dealing with forks and Pull Requests

You can follow this workfrow to send patches to ALA. Try to have two remotes, your fork and the upstream ALA repo:

```
$ git remote -v
origin  git@github.com:vjrj/ala-install.git (fetch)
origin  git@github.com:vjrj/ala-install.git (push)
upstream        git@github.com:AtlasOfLivingAustralia/ala-install.git (fetch)
upstream        git@github.com:AtlasOfLivingAustralia/ala-install.git (push)
```

From time to time keep in sync your fork:

```
$ git fetch --all          # I'm in origin/master and I want to update with upstream
Fetching upstream
Fetching origin
```

and pull/rebase your fork:

```
$ git pull --rebase upstream develop
From github.com:AtlasOfLivingAustralia/ala-install
 * branch              develop     -> FETCH_HEAD
Already up to date.
Current branch develop is up to date.
```
When you want to send a PR:

```
$ git checkout -b some-new-feature    # I create a local branch to add something
Switched to a new branch 'some-new-feature'
```
Or directly forking from `develop`:

```
git checkout -b some-new-feature upstream/develop
```

Do some fix/enhancement in "whatever" file and commit it:

```
$ git commit whatever
$ git push origin some-new-feature
```
some this branch is pushed to your remote fork and you can send the PR from the github interface. Verify that the PR only have this whatever change.

## General ALA development/contribution recommendations

When doing pull requests (PRs):

1. Try to follow the current code indentation and style. Avoid unnecessary refactorizations.
1. Try send a unique PR per functionality, fix, or enhancement so it's more easy to review and merge (even revert if we need it). Don't send big PR with different changes. For instance, if you want to send a PR to fix some issue, only send the minimum changes in order to fix that issue and don't send unrelated code changes with that issue.
1. Try to add unit tests where ever possible (or add to existing tests with cases for the change)
1. Create an issue in the same repository and link the PR to the issue. In the issue, describe why the change was made and provide details so someone else can test the functionality, e.g. expected output before change and expected output after applying the PR change.
1. Related with i18n, try only to add additions and changes to English typically at `grails/i18n/messages.properties`. Other translations are done via [crowdin](https://crowdin.com/project/ala-i18n) and later synchronized automatically.
1. Try to do PR to `develop` branches (if exists) of each module.
1. Keep your local forks updated with the ALA repo by [setting your git upstream value](https://help.github.com/en/github/getting-started-with-github/fork-a-repo).
1. Before submitting a PR make sure you `rebase` your local branch.

## More information

See [[Development-Resources]] for more LA development wiki pages and more related information.
