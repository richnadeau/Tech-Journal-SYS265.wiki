Use these lines of code to install ansible on your controller.

____________________________________________________________________________________________________________________________

sudo apt-add-repository ppa:ansible/ansible

sudo apt-get update

sudo apt-get install sshpass ansible -y

sudo apt-get install python-pip python-setuptools -y

sudo pip install wheel pywinrm pywinrm[kerberos]

____________________________________________________________________________________________________________________________

Make sure deployer accounts are on your ansible linux boxes and they can sudo as well as do not need a password to elevate.

Create a key for running ansible as deployer on multiple boxes

__________________________________________________________________________________________________________________________

ssh-keygen -t rsa -C "sys265"

ssh-copy-id /home/deployer/.ssh/id_rsa.pub deployer@ansible1-rich

ssh-copy-id /home/deployer/.ssh/id_rsa.pub deployer@ansible2-rich

__________________________________________________________________________________________________________________________