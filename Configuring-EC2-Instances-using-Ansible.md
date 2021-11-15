* The deployed **EC2 instances are long-lived hosts**.
* For deployed resources that are _not_ long-lived, _do not use Ansible_.
* **Ansible** will ssh to the target host and configure the software on it appropriately.
* Depending on the playbook, **Ansible** will apply security settings, ssh settings, and application settings.

## Install Ansible

* Ansible is a **Python3** application.
* Install using `pip3`

```bash
pip3 install ansible
```


## Use Ansible to configure an EC2 Instance

### `hosts` file

* The `hosts` file lists each host known to Ansible.
* Do not confuse with `/etc/hosts`. The Ansible `hosts` file is in base directory of `swccg-infrastructure/ansible` where the `ansible.cfg` file is.
* The `hosts` file is effectively an INI file. The section header is a group of hostnames and how to connect to those hostnames.

```ini
[web]
useast2-web-002.starwarsccg.org ansible_ssh_host=useast2-web-002.starwarsccg.org ansible_host=useast2-web-002.starwarsccg.org ansible_connection=ssh ansible_ssh_port=22 host_key_checking=false ansible_ssh_user=devon ansible_ssh_private_key_file='~/.ssh/devon_starwar8.pem' ansible_ssh_common_args='-o StrictHostKeyChecking=no'
useast2-web-003.starwarsccg.org ansible_ssh_host=useast2-web-003.starwarsccg.org ansible_host=useast2-web-003.starwarsccg.org ansible_connection=ssh ansible_ssh_port=22 host_key_checking=false ansible_ssh_user=devon ansible_ssh_private_key_file='~/.ssh/devon_starwar8.pem' ansible_ssh_common_args='-o StrictHostKeyChecking=no'

[deckdb]
useast2-deckdb-001.starwarsccg.org ansible_ssh_host=useast2-deckdb-001.starwarsccg.org ansible_host=useast2-deckdb-001.starwarsccg.org ansible_connection=ssh ansible_ssh_port=22 host_key_checking=false ansible_ssh_user=devon ansible_ssh_private_key_file='~/.ssh/devon_starwar8.pem' ansible_ssh_common_args='-o StrictHostKeyChecking=no'
```
* The group name is then used by the ansible playbook
```yaml
---

- hosts:         'web'
  become:        true
  become_method: sudo
  gather_facts:  true
  pre_tasks:
    - debug:
        msg:
          - 'inventory_hostname..: {{ inventory_hostname }}'
          - 'ansible_architecture: {{ ansible_architecture }}'
          - 'mkcert arch.........: {% if ansible_architecture=="x86_64" %}amd64{% else %}arm64{% endif %}'
```

* The `hosts` file contains "normal" operating state. Note that the ssh username will never be the default `ec2-user` or `ubuntu`. The ssh username should be specific to **YOU**.

```yaml
useast2-deckdb-001.starwarsccg.org ansible_ssh_host=useast2-deckdb-001.starwarsccg.org ansible_host=useast2-deckdb-001.starwarsccg.org ansible_connection=ssh ansible_ssh_port=22 host_key_checking=false ansible_ssh_user=devon ansible_ssh_private_key_file='~/.ssh/devon_starwar8.pem' ansible_ssh_common_args='-o StrictHostKeyChecking=no'
```

* For initial configuration of a new host in the `hosts` file, set the username and ssh keys appropriately. After running the playbook and the `users` role, **the default user may no longer exist.**


### Playbooks

* There is a `playbooks` subdirectory containing the list of playbooks defined by their target host group.
  * `gemp.yaml` is for **gemp** hosts.
  * `web.yaml` is for **web** hosts.
  * `deckdb.yaml` is for **deckdb** hosts.
* There may be overlapping configuration similarities between host types. For example, every host should get the `security` and `users` roles.
* Roles are re-usable code collections which can be shared and applied to multiple targets.

### Run the Playbook!

* Only do this if you know what you are doing. When you apply a playbook, ansible is connecting to a remote target using SSH and configuring it according to the spec in ansible. **ANY pre-existing manual configuration WILL BE OVERWRITTEN** _without a prompt._

```bash
ansible-playbook -i hosts playbooks/gemp.yaml
```
