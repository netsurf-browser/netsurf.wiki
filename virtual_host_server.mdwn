[[!meta title="Virtual Host Server"]]
[[!meta author="Kyllikki"]]
[[!meta date="2017-09-06T11:57:28Z"]]


[[!toc]] The system providing the
virtual host services for the NetSurf project is currently named phoenix.

Access is \*only\* via the NetSurf VPN. For VPN access contact vince@netsurf-browser.org Developers can also use their ssh key access to ci.netsurf-browser.org and on from there

if the DNS is unavailable IP address are:

    phoenix 192.168.211.50 
    phoenixii 192.168.211.51
    phoenixiii 192.168.211.52 
    phoenixiv 192.168.211.53

Creating a new VPS
------------------

Become superuser with sudo

### Debian

If you are creating a new Debian box there is a helper script (new-stretch-vps.sh ) which just just need to pass a system name to and you will get a 40G disc/ 512MB RAM system.

for example:

    new-stretch-vps.sh ciworker19

will create a system named ciworker19 with 40G of disc and 512MB of
memory with the Debian stretch boot iso connected to the cdrom drive.

The bridge interface MAC address should be edited to something like 0e:00:00:00:01:xx

    virsh edit ${VDSNAME}


### Fedora

create lvm device for the system

    lvcreate --size 40G -n ${VDSNAME} vg

Ensure the OS install dvd is in /var/lib/libvirt/images/

Create the virtual machine

    virt-install -n ${VDSNAME} -r 1024 \
    --disk path=/dev/mapper/vg-${VDSNAME},bus=virtio \
    --accelerate \
    --network=bridge:br0 \
    --connect=qemu:///system \
    --noautoconsole -v \
    --nographics \
    --os-type=linux \
    --location /var/lib/libvirt/images/Fedora-Server-dvd-x86_64-26-1.5.iso \
    --extra-args='console=tty0 console=ttyS0,115200n8 serial'

The bridge interface MAC address should be edited to something like 0e:00:00:00:01:xx

    virsh edit ${VDSNAME}

Once running the serial console can be used

    virsh console ${VDSNAME}


### Other

The manual setup for other systems is:

create lvm device for the system

    lvcreate --size 40G -n ${VDSNAME} vg

if the OS requires a cdrom install media download and place in
/var/lib/libvirt/images/

use virt install to create the new VM substitutig appropriate values
for volume name, memory, boot disc

    virt-install -n ${VDSNAME} -r 512 \
    --disk path=/dev/mapper/vg-${VDSNAME},bus=virtio \  
    -c /var/lib/libvirt/images/cd54.iso \
    --accelerate --network=bridge:br0 \
    --connect=qemu:///system \
    --vnc --noautoconsole -v

Admin
-----

You can either use virsh on phoenix to directly admin consoles or
alternatively use virt-admin over the VPN which is by far the easier
option.

Setup
-----

Phoenix is currently in its fourth iteration (phoenixiv) which is a
supermicro 1u dual socket E5-2680v2 with 64G of DDR3 memory.

### Network

network configuration is a l2tp tunnel over a wireguard point to point link.

to setup a new wireguard link:

on ci.netsurf-browser.org:

might need to update dnsmasq interfaces

    # cd /etc/wireguard/
	# umask 077; wg genkey | tee phoenixiv.key | wg pubkey > phoenixiv.pub
	# echo "" >>wg0.conf
	# echo "# phoenixiv peer" >> wg0.conf
	# echo "[Peer]" >> wg0.conf
	# echo "PublicKey = $(cat phoenixiv.pub)" >> wg0.conf
	# echo "AllowedIPs = 172.16.100.4/32 >> wg0.conf

edit `/etc/network/interfaces.d/wg0` to add `post-up` and `pre-down` entries for the additional l2tp link

edit `firewall.sh` to add l2tp ingress port e.g. 5002

on the remote system:

install wireguard and bridge-utils

`/etc/network/interfaces.d/br0` create a bridge on br0 which the l2tp link is inserted into when it comes up

    auto br0
    iface br0 inet static
        bridge_ports tap_netsurf
        address 192.168.211.53
        netmask 255.255.255.0
        network 192.168.211.0
        broadcast 192.168.211.255
        bridge_fd 9
        bridge_hello 2
        bridge_maxage 12
        bridge_stp off


`/etc/network/interfaces.d/wg0` creates the wireguard link

    auto wg0
    iface wg0 inet static
    	address 172.16.100.4/24
    
        pre-up ip link add $IFACE type wireguard
    
	    pre-up wg setconf $IFACE /etc/wireguard/$IFACE.conf
    
	    post-up ip l2tp add tunnel tunnel_id 8000 peer_tunnel_id 7000 encap udp local 172.16.100.4 remote 172.16.100.1 udp_sport 6002 udp_dport 5002
	    post-up ip l2tp add session tunnel_id 8000 session_id 6000 peer_session_id 5000 name l2tpphoenixiv
	    post-up ip link set l2tpphoenixiv up mtu 1500
	    post-up brctl addif br0 l2tpphoenixiv
    
	    pre-down brctl delif br0 l2tpphoenixiv
	    pre-down ip l2tp del tunnel tunnel_id 8000
    
    	post-down ip link del $IFACE


`/etc/wireguard/wg0.conf` configures the remote client

    [Interface]
    
    PrivateKey = XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX=
    
    [Peer]
    
    PublicKey = XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX=
    
    AllowedIPs = 172.16.100.0/24
    
    # endpoint is ip address as dns not available here
    # ci.netsurf-browser.org = 93.93.129.191
    Endpoint = 93.93.129.191:51820
    PersistentKeepalive = 20


### virtualisation

    # apt install --no-install-recommends qemu-system libvirt-clients libvirt-daemon-system ovmf
	# adduser vince libvirt
	
