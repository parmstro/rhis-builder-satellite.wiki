This is what you need to get started with this repository.

The model that we use in the rhis-builder projects is similar to how you start up an OpenShift cluster. Start with a provisioner node. The provisioner node can be your laptop or a system in a cloud or data center. Everything here uses ansible and certified collections from Ansible Hub on console.redhat.com to build out the environment. Accordingly, your provisioner node needs, a current version of ansible. We are typically building from a provisioner node running RHEL 9. Any system capable of running a recent version of ansible-core should work.

```
$ ansible --version
ansible [core 2.14.2]
  config file = /etc/ansible/ansible.cfg
  ...
  python version = 3.9.18 (main, Jul  3 2024, 00:00:00) [GCC 11.4.1 20231218 (Red Hat 11.4.1-3)] (/usr/bin/python3)
  jinja version = 3.1.2
  libyaml = True
```
The requirements.txt and requirements.yml files should pull in any dependencies that you need.

We are pulling collections from:
https://console.redhat.com/api/automation-hub/content/published/
