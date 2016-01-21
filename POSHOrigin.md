## Overview
Infrastructure as Code, or Programmable Infrastructure as some people call it, is meant to describe your infrastructure as an executable configuration in the form of code and is an important concept when thinking about DevOps. Once your infrastructure is described in this way, it can be version controlled, allowing you to see changes over time (this can also serve as a form of backup for your infrastructure).

The configuration files and code that describes your infrastructure has the added benefit as acting as documentation. We all know that traditional documentation in the form of Visio diagrams and Word documents are essentially obsolete the minute that new server or application enters production. Inevitably something in the environment is manually changed and nobody bothers or remembers to update the documentation. With Infrastructure as Code, you make changes to the environment by **CHANGING THE DOCUMENTATION**. Manually making changes to infrastructure is counter to the Infrastructure as Code concept.

POSHOrigin is a framework to manage the desired state of your infrastructure resources via simple and easy to understand configuration files. With POSHOrigin, you can provision infrastructure resources that typical configuration management tools are not designed to manage such as creating virtual machines, load balancer resources, DNS records, etc. POSHOrigin uses PowerShell DSC as the engine to test and remediate your infrastructure via custom DSC modules/resources that do the heavy lifting to bring your infrastructure into the desired state.

##How does it work?

When POSHOrigin processes your configuration files, it converts that desired state into a DSC configuration that is then applied to your local machine, or to a remote provisioner machine. This DSC configuration is a little different than typical DSC configurations designed to manage the state of the machine the configuration is applied to. Instead, this configuration and the custom DSC resources behind it, use the target machine as a proxy for testing the remote infrastructure resources are in the desired state and then using APIs specific to the resource to bring it into the desired state.

##Infrastructure Resources you can manage with POSHOrigin

Here are a few use cases for POSHOrigin. Any infrastructure resource that have an API available could be exposed as a custom POSHOrigin DSC [[resource|Resources]]. Using this framework, you can model your entire infrastructure as code.

* Make sure that the virtual machine **VM01** exists on vSphere server **vsphere01.mydomain.com** and has **2** vCPU and **4GB** of vRAM.
* Make sure that the Citrix NetScaler **netscaler01.mydomain.com** has a VIP setup with IP address **192.168.100.200** and that it is using **roundrobin** as it's load balancing method.
