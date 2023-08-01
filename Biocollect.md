# BioCollect

This document gives an overview of Biocollect use, for instance explaining its user permissions system.

## Roles

The user roles in BioCollect include:

1. **Administrator**
2. **Moderator**
3. **Editor**
4. **Project Participant**

Note: The role of **CaseManager** is used by another application that shares the ecodata server-side application and database.

### Administrator

Admin provides full administrator rights at the project level. Every project must have at least one admin, and the project creator is automatically associated with the project with the admin role. Admins can see and edit all configurations, artifacts, data records, etc.

### Moderator

Moderators have most admin rights. They can edit their own and others' records, verify records, as well as embargo and release records. However, moderators do not have access to the Admin tab and hence can't edit project and survey configurations.

### Editor

Editors are specifically added as members of a project and can create and edit their own records. They can see and download embargoed data, and view all project artifacts. This role is particularly for non-public surveys.

### Project Participant

Project Participant is a special role allocated to any public person who contributes data records to a survey which is configured to allow public data contributions.

These roles facilitate a wide range of configuration options which support most likely use cases - public/non-public, moderation, verification, etc.
