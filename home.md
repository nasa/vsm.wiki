# Module Dependencies

I built this with Python 2.7. I don't know how many other versions might work. Some people have found that they need to install some missing modules:

```
pip install enum34
pip install netifaces
```

# System Requirements
The Video Stream Manager must have access to a Zeroconf service on it's machine. Common implementations are Avahi on Linux and Bonjour on Mac. This is how the VSM automatically discovers instances of EDGE. EDGE instances must also have a Zeroconf service running on their machines. This is how they advertise their existence to the VSM.

For instance, on Linux:

```bash
sudo /sbin/avahi-daemon -D
```

# EDGE Requirements
EDGE's `gui/web_commanding_server.tcl` needs a tweak to expose some information. The quick and easy way is to replace it with [this file](/uploads/8914f8b2ce8b4c5c341bfbd0cb6a5392/web_commanding_server.tcl). The slower but more correct way is to put that file in your USERDATA area and modify your config file to tell EDGE to load that one instead of the stock version. Take the easy path.

# How to Run
```bash
vsm.py [config_file]
```

# Configuration File
Configuration files are optional, written in JSON, and support the following fields:
* `port:` The port on which the VSM's HTTP server runs, over which clients can request video streams. Defaults to 12345.
* `blacklist:` A list of machine names or ip-addresses whose EDGE instances will not be used to service client requests. Ignored if `whitelist` is present.
* `whitelist:` A list of machine names or ip-addresses whose EDGE instances are exclusively used to service client requests. Specifying a whitelist effectively blacklists all other machines.

If neither a whitelist nor a blacklist is specified, all discovered EDGE instances will be used. See [example_config.json](https://esgl-gitlab.jsc.nasa.gov/dbankier/vsm/blob/master/example_config.json) for an example.

# Accessing Via a Browser
You can use a browser to view the VSM's state and connect to video streams by pointing it to the VSM's address. The default, for example, is `127.0.0.1:12345`.
