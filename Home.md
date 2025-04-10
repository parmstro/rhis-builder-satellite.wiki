# Start Here

### Helping out

A quick note. I know that most of you have experience with these things, but we also work with people with less experience. So, please bear with us if a lot of items that you know are spelled out. If you have any comments, tips, tricks or suggestions to add to the documentation, wiki or README.md file, PRs are greatly appreciated. Let's share the wealth! And absolutely contribute code!

If you haven't been there yet, please visit the [rhis-builder-provisioner wiki](https://github.com/parmstro/rhis-builder-provisioner/wiki) first

***

This is one of the big pieces in the Red Hat Infrastructure Standard and arguably the configuration requiring the most attention. Satellite deployment can be as complicated as - well, deploying an orbital Satellite (or several). We are going to make it a repeatable process here.

If you have been following along, we started with:
* [rhis-builder-provisioner](https://github.com/parmstro/rhis-builder-provisioner) - Create a provisioning server
* [rhis-builder-baremetal-init](https://github.com/parmstro/rhis-builder-baremetal-init) - Create our bootstrap nodes
* [rhis-builder-baremetal-idm](https://github.com/parmstro/rhis-builder-idm) - Turn the first node into an IdM Primary

Now we are turning the second node into a Satellite Primary. The primary will help us build out all the rest of the environment, no matter where it needs to be, baremetal, hypervisor, container or cloud.

***

### I'm in a hurry and I have done this before

You are an old hand at this. You know Satellite deeply, have your Red Hat account information, subscriptions, etc.. and have done lots of ansible. OK. 

*Fork it. Clone it.* ***Configure it...***

Note: As part of this build we are creating compute resources that access hypervisor platforms like KVM, HyperV, VMware and cloud platforms. Each of them will have their own requirements for service accounts or access tokens that you need to configure as part of the yaml definitions for your environment. Please note any of the compute resource specific requirement for permissions to build systems against your target environment. Requirements for the various compute resource types can be found in the documentation or in the Red Hat Knowledge Base: 
  - [VMware](https://access.redhat.com/solutions/1339483)
  - [Azure](https://docs.redhat.com/en/documentation/red_hat_satellite/6.16/html/provisioning_hosts/provisioning_cloud_instances_on_microsoft_azure_resource_manager_azure-provisioning)
  - [AWS](https://docs.redhat.com/en/documentation/red_hat_satellite/6.16/html/provisioning_hosts/provisioning_cloud_instances_in_amazon_ec2_ec2-provisioning#Adding_an_Amazon_EC2_Connection_to_Server_ec2-provisioning) 
  - [Google](https://docs.redhat.com/en/documentation/red_hat_satellite/6.16/html/provisioning_hosts/provisioning_cloud_instances_on_google_compute_engine_gce-provisioning)

#### Configuration

Start with the rhis-builder-vault_SAMPLE.yml file and set up your ansible secrets.

Then examine all the files in the host_vars/satellite.example.ca directory. These contain the sample configurations for an RHIS deployment for EXAMPLE.CA. Create a folder for the FQDN of your Satellite Primary and copy all the files from the satellite.example.ca directory into your new satellite directory. 

Carefully review the settings. Of each file. You can use the run_role.yml, run_role_task.yml and run_task.yml files to quickly test configurations independently. The main.yml file gives the ***necessary*** order in which task need to be done. In order to create certain objects in Satellite efficiently, dependent objects need to exist. Going out of the order will slow you down. As you know, you don't have to implement everything, so feel free to delete the configurations that you don't need. 

***

### Give me the details, I can take it!

For the rest of the wiki we will explore the remainder of the configuration in detail. And talk a lot about Satellite what it does and why we want it to do it. So Click Next.

***

**Next:** **[2. What rhis-builder-satellite does and does not do.](https://github.com/parmstro/rhis-builder-satellite/wiki/2.-What-rhis%E2%80%90builder%E2%80%90satellite-does-and-does-not-do)**
