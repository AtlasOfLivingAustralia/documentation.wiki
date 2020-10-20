---
marp: true
theme: default
paginate: true
---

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

---
# Remote Support Sessions for Living Atlas Portal Deployment

Manash Shah
Swedish Museum of Natural History

---

# Atlas of living Australia
	
* Open source IT infrastructure
* Multiple components
* Microservices based architecture

### ala-install

* Repository for setting up ALA components

https://github.com/atlasoflivingaustralia/ala-install

--- 

# Ansible 
	
* Provisioning
* Configuration management
* Application deployment
* Infrastructure as code

# Ansible playbook

* Execute configuration, deployment, and orchestration functions.
* Describe a policy or a set of steps.
* Manage configurations and deployments 
* Human-readable, basic text language

--- 

# Ansible roles

* Organize related vars_files, tasks, handlers and other Ansible artifacts
* Reuse and share

# Ansible inventories

* Inventory file defines the hosts or groups of hosts upon which commands, modules, and tasks in a playbook operate.
* Configuration variables

---

# Tool: generator-living-atlas

* Simplify the configuration, installation & maintainence
* Get a functional configuration for the setup using ansible
* Scaffolds necessary ALA inventory files
* Interactive
* Possible to rerun to add or update modules

    https://github.com/living-atlases/generator-living-atlas
    https://www.npmjs.com/package/generator-living-atlas

    Web: https://generator.l-a.site/

---

![](yo-living-atlas.gif)

---

![](la-generator.png)

---

# Remote Sessions

* Conducted by Technical coordinator
* Introduction to LA platform 
* Bootstrapping a new LA instance
* Test Installation or Production deployments
* Sessions prepared and conducted remotely

---

# Includes

* Using LA generator to create/update the inventory files.
* Virtual Machine provisioning.
* Installation of modules
* Post installation steps

---

# Where to now...

* Data and content management.
* Security management.
* Customization.
* Scaling and moving to production.

---

# Feedback from sessions until now

* All the participants found the session helpful; useful to have an idea about the framework and helped get up to speed with LA installation and configuration
* recommend newcomers to use these sessions because the explanation was very good and it’s a good way to understand implementation of the software
* Room for improvement: The virtualized environment we used was already set up, it could be more helpful if the sessions involved setting up the environment.
