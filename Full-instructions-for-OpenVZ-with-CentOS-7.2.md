Note:

To make this work on OpenVZ with TUN enabled on buyvm.net servers running CentOS 7.2, I did the following:

1. Do this, I don't know why

       wget http://mirror.nl.leaseweb.net/epel/6/i386/epel-release-6-8.noarch.rpm
       rpm -ivh ./epel-release-6-8.noarch.rpm
       yum install xl2tpd

 1. Normal curl and setup of this script
 2. `chkconfig vpn-assist on`
 3. Set up IPtables

        iptables -A INPUT -p esp -j ACCEPT
        iptables -A INPUT -p udp --dport 500 -j ACCEPT
        iptables -A INPUT -p udp --dport 1701 -j ACCEPT
        iptables -A INPUT -p udp --dport 4500 -j ACCEPT
        iptables -A POSTROUTING -t nat -s 10.0.0.0/8 -j SNAT --to-source YOURSERVERIP_GOES_HERE

 4. Save IPTables, see https://serverfault.com/a/656214/54155

        apt-get install iptables-services
        yum install -y iptables-services
        sudo systemctl enable iptables.service
        systemctl enable iptables.service
        /usr/libexec/iptables/iptables.init save

5. Run `service vpn-assist start`