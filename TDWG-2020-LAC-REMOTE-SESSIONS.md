
---
# Remote Support Sessions for Living Atlas Portal Deployment

Manash Shah

Swedish Museum of Natural History

---

# Atlas of Living Australia (ALA)
	
* Open source IT infrastructure
* Multiple components
* Microservices based architecture

### ala-install


* The repository for the official code to deploy and maintain a LA portal is at: 

  https://github.com/atlasoflivingaustralia/ala-install

* Ansible software is used.

--- 

# Ansible 
	
* Provisioning
* Configuration management
* Application deployment
* Infrastructure as code 

--- 

# Ansible (cont)

* that means that we setup and maintain any LA Portal with this common code
* ... that describes the different steps to achieve it
* ... without manual work in the servers
* ... and with an human-readable basic text language 
* ... install this, copy that, etc

--- 

# Ansible inventories

* But to do this we need set up some variables defining each LA portal, 
* ... these are the ansible inventories
* ... which provides information about each LA site
* ... like domain, organization name, name of the servers to use, contact email, etcetera

---

# Tool: generator-living-atlas

* A utility that helps you to obtain these inventories for your site
* Simplify the configuration, installation & maintainence
* Get a functional configuration for the setup using ansible ala-install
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
