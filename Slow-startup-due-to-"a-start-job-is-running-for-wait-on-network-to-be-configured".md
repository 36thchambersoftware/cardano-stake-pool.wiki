Edit network configuration file(s)

    sudo vim /etc/netplan/00-installer-config-wifi.yaml
    sudo vim /etc/netplan/00-installer-config.yaml

Add optional flag to each adapter like this:

    # This is the network config written by 'subiquity'
    network:
      ethernets:
        enp1s0:
          optional: true
          dhcp4: true
      version: 2

Save and close, then apply new settings and reboot

    sudo netplan apply
    sudo reboot

Credit: https://askubuntu.com/questions/972215/a-start-job-is-running-for-wait-for-network-to-be-configured-ubuntu-server-17-1