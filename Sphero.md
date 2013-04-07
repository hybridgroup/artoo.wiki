## Connecting to Sphero using Artoo

You can connect to one or more Sphero devices ([http://www.gosphero.com/](http://www.gosphero.com/)). There is a [Sphero Ruby gem located here](https://github.com/hybridgroup/sphero) that supports socket-based communication. To use it, simply:

``
gem install hybridgroup-sphero
``

The latency on the initial connection is fairly high on all Bluetooth devices. The best way to get around this is to use a socket to serial utility to establish the connection with the Sphero. The initial connecting process might require a few retries, but once connected performance is fine.