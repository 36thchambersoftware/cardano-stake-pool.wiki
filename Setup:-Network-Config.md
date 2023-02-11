Find the netplan config file and edit that

    sudo vim /etc/netplan/00-installer-config.yaml

Add a flag so the boot process doesn't hang waiting for network configuration. The flag `optional: true` refers to the individual network devices, ie the lan port in this example. 

    optional: true

The whole file might look like this.

    # This is the network config written by 'subiquity'
    network:
      ethernets:
        enp1s0:
          optional: true
          dhcp4: true
      version: 2