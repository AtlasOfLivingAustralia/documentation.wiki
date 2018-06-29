The NBN Atlas Wales can be found here: https://scotland.nbnatlas.org/. It is a hub of the [[NBN Atlas|NBN-Atlas-production-environment]] and was launched in April 2017.

## NBN Atlas Wales development
The NBN Trust employs one full-time developer to manage, support and develop the NBN Atlas and country hubs.

## NBN Atlas Wales architecture
The NBN Atlas Wales uses the following hub-specific user-facing ALA components:
* bie
* biocache-hubs
* regions
* spatial-portal

(Not so) current production environment diagram:
![](https://raw.githubusercontent.com/nbnuk/als-install/master/Arch.jpg)

The NBN Atlas Wales hub-specific front-end components are hosted on EC2 t2.micro instances, except for the spatial portal which is a t2.medium instance. 

## Overview of content and users
The NBN Atlas Wales holds: 
* xx million species records
