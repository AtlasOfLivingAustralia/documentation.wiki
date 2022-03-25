## Intro

[pipelines playbook](https://github.com/AtlasOfLivingAustralia/ala-install/blob/master/ansible/pipelines.yml) includes a role to install configure and use jenkins for pipelines data processing jobs.

![](img/pipelines-jenkins-2.png)


## Additional steps

### Extra plugins requirements

Follow the role [README](https://github.com/AtlasOfLivingAustralia/ala-install/tree/master/ansible/roles/pipelines_jenkins#readme) to install some jenkins plugins dependencies.

### Add ssh credentials 

(...)

### Add the Jenkins slaves

(...)

## Script approvals

Some of these preconfigured jobs will need some extra script approval during their first Run:

Navigate to jenkins > Manage jenkins > In-process Script Approval

![](img/pipelines-jenkins-3a-approval.png)

![](img/pipelines-jenkins-3-approval.png)

![](img/pipelines-jenkins-4-approval.png)

## Verify master label

![](img/pipelines-jenkins-5-labels.png)

Navigate to jenkins > Manage jenkins > Configure > Labels and verify that your jenkins has a correct Label that match your spark and pipelines node name
