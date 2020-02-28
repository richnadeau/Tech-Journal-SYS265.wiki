To start, we need to wget https://raw.githubusercontent.com/ansible/ansible/devel/examples/scripts/ConfigureRemotingForAnsible.ps1. Then we will unblock-file, run the script, then make sure its enabled by running -Verbose

wget https://raw.githubusercontent.com/ansible/ansible/devel/examples/scripts/ConfigureRemotingForAnsible.ps1 -outfile ansible.ps1

(As Administrator navigate to where the script is)

Unblock-File .\ansible.ps1

.\ansible.ps1

.\absible.ps1 -Verbose