To see the ports on your CentOS box:

#nmcli connection

Modifying a connection with nmcli:

#nmcli connection modify <port_name> ipv4.addresses <new_ipv4_address_with_subnet>

Restarting network on CentOS 8:

#systemctl restart NetworkManager