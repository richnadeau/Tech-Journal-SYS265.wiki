Edit the file with vi or nano: /etc/netplan/50-cloud-init.yaml

**Example Syntax -**
______________________________________________________________________

     network:

          ethernets:

                <net_adapter_name>:

                    dhcp4: (yes/no)

                    addresses: (ip address)

                    gateway4: (gateway ip)

                    nameservers:

                         search: (domain name)

                         addresses: (dns ip(s))

          version: 2

_______________________________________________________________________

When done, sudo apply netplan to apply these settings to ubuntu.