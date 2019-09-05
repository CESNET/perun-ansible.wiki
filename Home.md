# Ansible Best Practices for Perun Deployment

## Terminology
The basic unit of work in Ansible is called a **task**, which is implemented by a _module_. There are many modules readily available (see [list of all Ansible modules](https://docs.ansible.com/ansible/latest/modules/list_of_all_modules.html)), the most used are:
* [debug](https://docs.ansible.com/ansible/latest/modules/debug_module.html) - prints debug messages
* [assert](https://docs.ansible.com/ansible/latest/modules/assert_module.html) - checks required conditions
* [file](https://docs.ansible.com/ansible/latest/modules/file_module.html) - creates, removes, detects; files, directories, symlinks, hardlinks
* [copy](https://docs.ansible.com/ansible/latest/modules/copy_module.html) - copies a file
* [template](https://docs.ansible.com/ansible/latest/modules/template_module.html) - creates a file from a template by inserting values of variables 
* [lineinfile](https://docs.ansible.com/ansible/latest/modules/lineinfile_module.html) - edits or creates a line in a text file
* [blockinfile](https://docs.ansible.com/ansible/latest/modules/blockinfile_module.html) - edits or creates a block of multiple lines in a text file
* [package](https://docs.ansible.com/ansible/latest/modules/package_module.html) - installs, upgrades or removes software packages
* [systemd](https://docs.ansible.com/ansible/latest/modules/systemd_module.html) - manages systemd services

A series of tasks performed to fulfill some purpose is called a **role**. Roles can be reused, a role should be kept in a separate git repository (with name prefixed with ansible-role-) and published in [Ansible Galaxy](https://galaxy.ansible.com/). We have a few of them:
* role [cesnet.itfg_cas](https://galaxy.ansible.com/cesnet/igtf_cas) in repo https://github.com/CESNET/ansible-role-igtf-cas
* role [cesnet.apache_tls](https://galaxy.ansible.com/cesnet/apache_tls) in repo https://github.com/CESNET/ansible-role-apache-tls
* role [cesnet.metacentrum_monitoring](https://galaxy.ansible.com/cesnet/metacentrum_monitoring) in repo https://github.com/CESNET/ansible-role-metacentrum-monitoring
* role [cesnet.unattended_upgrades](https://galaxy.ansible.com/cesnet/unattended_upgrades) in repo https://github.com/CESNET/ansible-role-unattended-upgrades

A collection of roles and tasks together with list of hosts is called a **play**. A set of plays is called a **playbook**.