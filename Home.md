Welcome to the mptun wiki!

### Test with ncat
Remember to open TCP Port `8096` on both sides.

#### Server side (Linux, RouterIP=142.120.21.30)
````bash
$ ncat -vl 192.168.xx.yy 8096
Ncat: Version 6.40 ( http://nmap.org/ncat )
Ncat: Listening on 192.168.yy.zz:8096
Ncat: Connection from 180.76.76.76.
Ncat: Connection from 180.76.76.76:55931.
mptun : mptun.c
......
$ ncat -vv 180.76.76.76 8096 < .bash_profile
Ncat: Connected to 180.76.76.76:8096.
Ncat: 433 bytes sent, 0 bytes received in 0.01 seconds.
......
$ sudo ./mptun -i tun1 -p 8096 -v 10.0.1.2 -t 10.0.1.1 -k Testtest
$ ifconfig tun1
tun1: flags=4305<UP,POINTOPOINT,RUNNING,NOARP,MULTICAST>  mtu 1500
        inet 10.0.1.2  netmask 255.255.255.255  destination 10.0.1.1
        unspec 00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00  txqueuelen 500  (UNSPEC)
        RX packets 66  bytes 40089 (39.1 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 51  bytes 2860 (2.7 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
$ ncat -vl 10.0.1.2
Ncat: Listening on 10.0.1.2:31337
Ncat: Connection from 10.0.1.1.
Ncat: Connection from 10.0.1.1:55852.
# $HOME/.profile	This script file is run by bash if $HOME/.bash_profile and .bash_login don't exist
......
````

#### Client side (Mac, RouterIP=180.76.76.76)
````bash
ncat -v 142.120.21.30 8096 < Makefile
Ncat: Version 6.47 ( http://nmap.org/ncat )
Ncat: Connected to 142.120.21.30:8096.
Ncat: 57 bytes sent, 0 bytes received in 0.01 seconds.
$ ncat -vvl 192.168.zz.101 8096
Ncat: Listening on 192.168.zz.101:8096
Ncat: Connection from 142.120.21.30.
Ncat: Connection from 142.120.21.30:39584.
......
NCAT DEBUG: Closing connection.
$ sudo ./mptun -i tun0 -p 8096 -v 10.0.1.1 -t 10.0.1.2 -k Testtest -r 142.120.21.30 -l 192.168.zz.101
$ ifconfig utun0
utun0: flags=8051<UP,POINTOPOINT,RUNNING,MULTICAST> mtu 1380
	inet 10.0.1.1 --> 10.0.1.2 netmask 0xffffffff
$ ncat -v 10.0.1.2  < .profile
Ncat: Connected to 10.0.1.2:31337.
Ncat: 7317 bytes sent, 0 bytes received in 0.01 seconds.
````
