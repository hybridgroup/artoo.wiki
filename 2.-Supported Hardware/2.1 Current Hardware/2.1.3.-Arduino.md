## Connecting to Arduino using Artoo

You can connect to any Arduino-like device that supports the Firmata protocol ([http://www.firmata.org/wiki/Main_Page](http://www.firmata.org/wiki/Main_Page)). There is a [fork of the Firmata Ruby gem located here](https://github.com/hybridgroup/firmata) that supports socket-based communication. To use it, simply:

``
gem install hybridgroup-firmata
``