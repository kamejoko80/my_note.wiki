--------------------------------------------------
RIOT 

http://www.onewrt.com/cc1101-6lowpan-in-riot-os/

https://github.com/airfy/RIOT/tree/airfy-home-ethos-dev/boards/airfy-home

https://www.mail-archive.com/users@riot-os.org/msg00302.html

https://www.mail-archive.com/users@riot-os.org/thrd2.html

// Contiki with F4

http://vedder.se/2013/10/a-contiki-port-for-my-custom-cc2520stm32f4-boards/

http://www.libelium.com/products/waspmote-mote-runner-6lowpan/

--------------------------------------------------

Tham khao them :

http://wpan.cakelab.org/#_wpan_tools

https://bergzand.net/6lowpan-on-linux-with-raspberry-pis.html

https://wiki.analog.com/resources/tools-software/linux-drivers/networking-mac802154/adf7242

https://code.google.com/archive/p/linux-wsn/

http://www.iij-ii.co.jp/lab/seminars/slides/iijlab-seminar-20130807.pdf

http://www.embedded.com/electronics-blogs/embedded-cloud-talkers/4236873/How-to-setup-a-6LoWPAN-network

http://www.atmel.com/Images/doc8240.pdf

http://www.electronicsfaq.com/2012/12/simple-tcp-client-server-sockets.html

http://processors.wiki.ti.com/index.php/Contiki-6LOWPAN-BBB

Kernel patch :

https://github.com/beagleboard/kernel/tree/3.8/patches/6lowpan

https://github.com/RIOT-OS/RIOT/issues/3588

For Debian S5P4418 :

1> Building user space tool : 

   - http://linux-zigbee.sourceforge.net/cgi-bin/trac.cgi/wiki/BuildingUserspaceTools

   - $ apt-get install automake libtool pkg-config 

   - $ apt-get install libnl-3-dev
   
   - $ apt-get install bison
   
   - $ apt-get intall flex
 
   - $ apt-get install libnl-genl-3-dev    

   - $ git clone https://github.com/kamejoko80/lowpan-tools.git
 
2> See this turtorial : http://linux-zigbee.sourceforge.net/cgi-bin/trac.cgi/wiki/GettingStarted-0.2


Problems : 

[https://sourceforge.net/p/linux-zigbee/mailman/message/29114562/](https://sourceforge.net/p/linux-zigbee/mailman/message/29114562/)

[http://bbs.csdn.net/topics/390534019](http://bbs.csdn.net/topics/390534019)
 
Using : insmod fakelb.ko numlbs=3 instead adddev

insmod fakelb.ko numlbs=3

iz add wpan-phy0

iz add wpan-phy1

iz add wpan-phy2

ip link set wpan0 address de:ad:be:af:ca:fe:ba:be

ip link set wpan1 address ca:fe:ca:fe:ca:fe:ca:fe

ip link set wpan2 address be:be:be:be:be:be:be:be

ifconfig wpan0 up

ifconfig wpan1 up

ifconfig wpan2 up

izcoordinator -d tmp -l lease -i wpan0 -p 0x777 -s 1 -c 11

iz assoc wpan1 777 1 11 short

iz assoc wpan2 777 1 11 short
 