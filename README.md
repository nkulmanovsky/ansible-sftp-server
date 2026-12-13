### SFTP Server
This repository documents the steps to provision an sftp server on RHEL10 with ansible.
## Adding System Administrators 
Before running the playbook login to the sftp server and create the sftp users by running the command below.
```
adduser <new-user>
```
Users also need to be added to `ansible-sftp-server/group_vars/all.yml` under the `administrators` list. 
```
administrators:
  - user
  - new-user
```
**Connecting with SSH**

To ssh into the sftp server and use sftp users will need to be added to `ssh_users` in `ansible-sftp-server/group_vars/all.yml` and copy their public key to `/home/ansible/ssh_keys` on the control node.

Once completed the playbook can be run to execute the tasks. 

```
sudo -u ansible ansible-playbook -i <env>/hosts.yml playbook.yml
```
**Configuring MFA for Administrators**
After initial login the new user should run `google-authenticator -s /var/lib/google-authenticator/<user-name>/.google_authenticator` to set up their MFA.

## Removing Users
Run the following command on the sftp server to delete a user.
```
sudo userdel -r username
```
Once the user is removed from the system they will need to be removed from the `administrators` and `ssh_users` list in `ansible-sftp-server/group_vars/all.yml` on the control node.
```
administrators:
  - user
  - new-user

ssh_users:
  - user
  - new-user
```
Their public key will also need to be removed from `/home/ansible/ssh_keys` on the control node and their `/var/lib/google-authenticator/<username>/.google_authenticator` directory on the sftp server needs to be removed by running the command below. 
```
rm -r /var/lib/google-authenticator/<username>/.google_authenticator
```

## Modifying the sftp configuration
An sshd_config.d drop-in file is used to override the sshd_config template that is deployed by importing `ansible-infrastrucure-baseline/roles/mfa/tasks/main.yml` in the playbook. Edit `ansible-sftp-server/roles/sftp/files/20-sftp.conf` for sftp specific configs and `ansible-sftp-server/roles/sftp/tasks/main.yml` to edit the sftp chroot directory permissions. 

Run the playbook to deploy changes. 
```
sudo -u ansible ansible-playbook -i prd/hosts.yml playbook.yml
```

**Modifying the firewall**
The firewall settings are defined in `firewall` in `ansible-sftp-server/group_vars/all.yml`. Source IPs and zones can be defined as shown in the example below. 
```
firewall:
  - set_default_zone: drop
  - zone: dmz
    service: ssh
    state: enabled
    masquerade: no
    runtime: true
    permanent: true
    source:
      - 10.10.10.10/32
      - 192.168.2.0/24
      - 172.16.4.6/32

  - zone: drop
    state: enabled
    runtime: true
    permanent: true
    interface: ens33
```
Run the playbook to deploy changes. 
```
sudo -u ansible ansible-playbook -i prd/hosts.yml playbook.yml
```
