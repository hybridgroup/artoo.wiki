## Using Socket To Serial Proxies

You will almost surely want to use a socket to serial proxy software to connect to hardware, instead of using serial port connections directly. Here are a few options that have been tested with Artoo on specific platforms:

### socat

http://www.dest-unreach.org/socat/

Flexible command line utility, all params can be passed via command line.

[Windows version](http://blog.gentilkiwi.com/programmes/socat#englishversion)

Examples:

Arduino
~~~
$ socat -d -d -d TCP-LISTEN:8023,fork /dev/ttyACM0,raw,b57600,nonblock
~~~
Sphero
~~~
$ socat TCP-LISTEN:8023,fork /dev/rfcomm1,raw,b115200,echo=0
~~~

### Tinkerproxy2

http://code.google.com/p/tinkerit/wiki/TinkerProxy

Supports both Windows/OSX, but only tested on OSX so far. Command line utility, requires external configuration file. Does not support failover.

### Multicomm

http://members.iinet.net.au/~mgl/MartysPlace/MultiCom.html

This an OSX only stand-alone application. Easy to setup/use. but only supports connecting to a single port at at time.
