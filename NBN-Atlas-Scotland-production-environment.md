The NBN Atlas Scotland can be found here: https://scotland.nbnatlas.org/. It is a hub of the [[NBN Atlas|NBN-Atlas-production-environment]] and was the first installation of the family of NBN Atlases, launched in 2016.

## NBN Atlas Scotland development
The NBN Trust employs one full-time developer to manage, support and develop the NBN Atlas and country hubs.

## NBN Atlas Scotland architecture
The NBN Atlas Scotland uses the following hub-specific user-facing ALA components:
* bie
* biocache-hubs
* regions
* spatial-portal

(Not so) current production environment diagram:
![](https://raw.githubusercontent.com/nbnuk/als-install/master/Arch.jpg)

The NBN Atlas Scotland hub-specific front-end components are hosted on EC2 t2.micro instances, except for the spatial portal which is a t2.medium instance. 

## Overview of content and users
The NBN Atlas Scotland holds: 
* xx million species records

