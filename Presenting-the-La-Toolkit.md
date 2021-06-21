---
marp: true
theme: gaia
_class: lead
paginate: true
html: true
backgroundColor: #fff
backgroundImage: url('https://raw.githubusercontent.com/living-atlases/artwork/master/hero-background.svg')
---

# Presenting the Living Atlases Toolkit

<style>
  section {
    background-image: linear-gradient(rgb(120, 181, 120), rgb(113, 177, 113));
    background-size: 50px 100%;
    background-repeat: no-repeat;
    background-color: #FFF;
    color: #4e565f;
  }

  a {color:#4ba2ce;text-decoration:none;}
  a:focus,a:hover{color:#2c79a1;text-decoration:underline;}
</style>

![bg left:35% 100%](https://raw.githubusercontent.com/living-atlases/artwork/master/icon.svg)

<sub>*Jun-2021*</sub>

Vicente J. Ruiz Jurado
*LA Technical Coordinator*
*also taking care of GBIF.es infra*

<!--
Technical note: this html presentation was generated from markdown with the command:
marp --html Presenting-the-La-Toolkit.md 
-->
---

## Atlas of Living Australia

Free/Libre and Open-Source Software for the aggregation and delivery of biodiversity data

![w:400](https://living-atlases.gbif.org/public/images/ALA.png)

<!-- Few to add to the well know ALA software -->

---

![bg 60%](https://raw.githubusercontent.com/living-atlases/artwork/master/la-logo.png)

<!-- 27 LA portals and growing -->

---

## ALA Install

- The official *software* to automatic deploy and maintain Living Atlases (LA) portals
- In other words: this code installs automatically the ALA software
- `ala-install` has 112,000 lines of code
- this is ≈ 10,000 admin tasks to deploy a small LA portal
- we avoid *manual* installation tasks
- In summary: let the machines do the work

https://github.com/atlasoflivingaustralia/ala-install

---

## Ansible

`ala-install` uses [ansible](https://www.ansible.com/) to automatize their deployments.

Using a metaphor:

- `ansible` is like a "kitchen robot",
- and `ala-install` is like our "recipes book" that describes with code how to install and maintain each LA Portal services automatically.

---

## Some advantages

- You can deploy your LA portal with the same deployment code that ALA and other LA portals use
- ... and this is independent of the size of your LA portal

<!-- ala-install is maintained by ALA and part of the LA community, so if something fails during deploy, probably it fails for others portals too -->

---

## But "recipes" needs "ingredients"

Each ansible "recipe" (in fact they are called **ansible playbooks**), needs your local "ingredients" (these are the **ansible inventories**).

There are some text files that describes your LA portal with info like:

- domain, organization name, contact email,
- the servers you want to use for each service, and how your services urls will look like,
- passwords and security info

<!-- and a big etcetera of configuration options -->

---

## Ansible inventories

In other words, with that inventories you define how `ala-install` will install your LA portal (or upgrade it in the future).

So each LA portal needs their custom **ansible inventories**, and with so many configuration options is *not an easy task*.

---

## We developed other tools

From the LA community we have developed previously other tools to help with these customizations like:

- the [Living Atlas Ansible Generator](https://github.com/living-atlases/generator-living-atlas), that helps you to generate your custom ansible inventories
- its [web version](https://generator.l-a.site/)
- some [base branding](https://github.com/living-atlases/base-branding/) that you can adapt to your portal with different themes

among [other tools](https://github.com/living-atlases/la-data-generator)...

---

## But this was not enough

- The deployment is still difficult for newcomers
- It requires some GNU/Linux deployment environment with all the tools (like `ansible`) well configured
- There are many options
- It requires some sysadmin knowledge
- It's not so clear how to maintain or upgrade a LA portal

<!-- so the same questions, doubts, errors and mistakes can be repeated on each new portal -->

---

## Introducing the

![bg w:80%](https://raw.githubusercontent.com/living-atlases/la-toolkit/master/web/img/la-toolkit-logo.svg)
![bg](https://raw.githubusercontent.com/living-atlases/la-toolkit/master/web/img/la-toolkit-back.svg)

---

<!-- _class: lead -->
This toolkit facilitates the
installation, maintenance and monitor
of Living Atlases portals

---

## How?

With an _user friendly interface_ we put all these parts together in an _up-to-date environment_ to perform the common installation & maintenance tasks of a LA portal.

---

<!-- _class: lead -->

This LA toolkit is like **a big assistant** of the different phases and tasks of the deployment and maintenance of a LA portal

![w:90%](https://raw.github.com/living-atlases/la-toolkit/master/screenshots/steps.png)

For new and existing LA portals

_Lets see it in action..._

---

![bg left](https://raw.githubusercontent.com/living-atlases/la-toolkit/master/web/img/la-toolkit-back.svg)

## Basic Portal Creation Demo

- Name, domain & other urls
- Your servers & services definition

:heavy_check_mark: easy configuration
:heavy_check_mark: contextual help

---

<!-- _class: lead -->

<video controls muted class="bg" width=800><source src="https://github.com/living-atlases/la-toolkit/blob/master/screenshots/creation.webm?raw=true" type="video/webm">Your browser does not support the video type.</video>

---

## Defining better your LA portal

![bg right](https://raw.githubusercontent.com/living-atlases/la-toolkit/master/web/img/la-toolkit-back.svg)

- Tips, advices and common errors
- Connectivity (IP address, etc)
- Shared web terminals

:heavy_check_mark: easy SSH configuration

---

<!-- _class: lead -->

<video controls muted class="bg" width=800><source src="https://github.com/living-atlases/la-toolkit/blob/master/screenshots/connectivity.webm?raw=true" type="video/webm">Your browser does not support the video type.</video>

---

## Deployment

![bg left](https://raw.githubusercontent.com/living-atlases/la-toolkit/master/web/img/la-toolkit-back.svg)

- `ansible` & `ala-install` based
- deploy stats, history, repeat previous deployment commands
- ≈ 1 hour to deploy a basic LA portal

:heavy_check_mark: periodic upgrade checks & related recommendations

---

<!-- _class: lead -->

<video controls muted class="bg" width=800><source src="https://github.com/living-atlases/la-toolkit/blob/master/screenshots/pre-deploy.webm?raw=true" type="video/webm">Your browser does not support the video type.</video>

---
<!-- _class: lead -->

<video controls muted class="bg" width=800><source src="https://github.com/living-atlases/la-toolkit/blob/master/screenshots/deploy.webm?raw=true" type="video/webm">Your browser does not support the video type.</video>

---

## Use other LA portals as inspiration

![bg right](https://raw.githubusercontent.com/living-atlases/la-toolkit/master/web/img/la-toolkit-back.svg)

---

<!-- _class: lead -->

<video controls muted class="bg" width=800><source src="https://github.com/living-atlases/la-toolkit/blob/master/screenshots/templates-small.webm?raw=true" type="video/webm">Your browser does not support the video type.</video>

---

## Monitor your portal

![bg left](https://raw.githubusercontent.com/living-atlases/la-toolkit/master/web/img/la-toolkit-back.svg)

- Status of your portal (health and errors)
- Access easily to different services and admin areas

:heavy_check_mark: Detect problems with one click

---

<!-- _class: lead -->

<video controls muted class="bg" width=800><source src="https://github.com/living-atlases/la-toolkit/blob/master/screenshots/monitor-la.webm?raw=true" type="video/webm">Your browser does not support the video type.</video>

---

## We use it in GBIF Spain too

![bg right](https://raw.githubusercontent.com/living-atlases/la-toolkit/master/web/img/la-toolkit-back.svg)

---

<!-- _class: lead -->

<video controls muted class="bg" width=800><source src="https://github.com/living-atlases/la-toolkit/blob/master/screenshots/monitor-small.webm?raw=true" type="video/webm">Your browser does not support the video type.</video>

---

## Other Goals

- _Self documentation_: it's full of contextual help and informative tip panels
- _Education and training_: The toolkit tries *not* to occult the internals of a LA portal management, so people interested can tweak and do the same tasks manually from the command line
- manage _several portals_ with one tool (useful for testing and production environments)

---

## Roadmap

Developed since Jan-2021, we want to continue:

- finishing some functionality, like branding deploy and other post-deploy tasks (in progress)
- LA Hubs support (in progress)
- Service redundancy support (in progress)
- SSL support via letsencrypt (in progress)
- adding support to the new **LA pipelines** (GBIF/ALA data processing) and other common production tasks

---

## Links

Demo:   http://toolkit-demo.l-a.site/
Try it: https://github.com/living-atlases/la-toolkit/

LA Community: https://living-atlases.gbif.org/

---

## Thanks indeed

vjrj@gbif.es
vjrj@comunes.org
https://github.com/vjrj
