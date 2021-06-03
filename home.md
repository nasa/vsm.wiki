# What Is It?
The Video Stream Manager (VSM) is a standalone Python application for optimizing the use of EDGE video streaming resources.

## The Problem: Limited Resources
EDGE allows an unlimited number of cameras to be defined, supporting views from every conceivable position and orientation. These cameras can be streamed to multiple clients, but only if the camera is being rendered by an instance of EDGE. The more cameras you want to render simultaneously, the more instances of EDGE you need. The more instances of EDGE you need, the more hardware resources you need. Hardware (and the time required to configure it) is expensive. No one can afford to render an infinite number of cameras. Therefore, given a limited pool of resources, we would like to allocate them such that we:

1. Maximize the number of independent simultaneous clients we can support.
1. Maximize the number of cameras available to clients.
1. Minimize the amount of information that has to be coded into the clients.

To date, there have been two approaches, which each have their shortfalls.

## Camera-Based Approach
In a camera-based approach, each instance of EDGE is dedicated to a single camera that never changes. In the diagram below, green elements are supported by the configuration, and red elements are not. Solid lines represent permanent associations, and dashed lines represent connections that can change.

[[uploads/camera-based-approach.png]]

This allows an unlimited number of clients to view each camera by streaming from the instance of EDGE rendering that camera. This maximizes criteria 1, as each client can switch between cameras without affecting other clients. However, criteria 2 is limited by the number of EDGE instances, as *only* the cameras that have been pre-selected to be rendered are available. As for criteria 3, each client has to know which instance of EDGE is rendering which camera. When the configuration changes, all clients have to be updated.

## Client-Based Approach
An alternative is to dedicate each instance of EDGE to a single client.

[[uploads/client-based-approach.png]]

This approach maximizes criteria 2 because each EDGE instance is free to render any camera the client requests. However, the number of *independent* clients (criteria 1) is limited to the number of EDGE instances. While multiple clients could certainly connect to the same EDGE instance, they cannot switch cameras without affecting all other clients connected to that instance. Concerning criteria 3, clients must know how to issue commands to EDGE.

## Resource-Based Approach
The limitations of the above approaches are due to a set of associations being permanent (either EDGE to camera, or client to EDGE). A camera-based approach requires fewer instances of EDGE when you have more clients than cameras, whereas a client-based approach is preferable when you have more cameras than clients. However, you may not have enough resources to fully support either approach, and the number of cameras and clients may change across scenarios, or even dynamically within the same scenario. Therefore, the optimal approach tends to flip back and forth over time. Ultimately, we need a solution that is more flexible. One that isn't based on the number of cameras or clients, but on the number of EDGE instances.

In a resource-based approach, all connections are dynamic, temporary, and managed through the VSM. Clients no longer need to know which EDGE instance is rendering which camera, nor do they need to send commands to EDGE. All they need to know is where to find the VSM and what camera they want to view. The VSM determines which EDGE instance to route the client to, commanding EDGE to change cameras if necessary.

In the animation below, there are no initial connections. The first client asks the VSM where to find Camera 1. The VSM surveys all EDGE instances, selects one that is available, and assigns EDGE 1 to render Camera 1. It then tells Client 1 to connect to EDGE 1.

[[uploads/resource-based-approach-1.gif]]

When a client requests a camera, the VSM first sees if any EDGE instance is already rendering that camera. If so, it routes the client to that instance.

[[uploads/resource-based-approach-2.gif]]

If the camera is not already being rendered, the VSM selects an available EDGE instance to render it and points the client to that instance. As more clients connect, the VSM directs requests such that the minimum number of EDGE instances are utilized.

[[uploads/resource-based-approach-3.gif]]

Eventually, you will run out of resources (EDGE instances), and requests for cameras not already being rendered will fail for both new clients and existing clients trying to switch cameras.

[[uploads/resource-based-approach-4.gif]]

Like the camera-based approach, we can service an unlimited number of clients with the existing set of cameras being rendered. The advantage here is that set can dynamically change as clients disconnect from EDGE instances.

[[uploads/resource-based-approach-5.gif]]

# Why Should I Use It?
The VSM saves you time and money by optimally utilizing your resources, thereby allowing you to purchase and configure fewer machines. It is never less efficient than a camera- or client-based approach, which suffer from scalability issues. With a camera-based approach, you must add another EDGE instance to support each additional camera. With a client-based approach, you must add another EDGE instance to support each additional client. With a resource-based approach, additional cameras and clients do not automatically necessitate adding more EDGE instances.

The VSM also reduces the amount of information that must be coded into clients. With a camera-based approach, clients have to know which instance of EDGE is rendering which camera. With a display-based approach, clients have to know which instance of EDGE is "theirs" and how to command it to switch cameras. Changes to the infrastructure require updates in all clients, which is a time-consuming and error-prone process. With a resource-based approach, EDGE-related information is centralized in the VSM. Clients only have to know where to find the VSM and how to speak a standard protocol. Infrastructure changes are transparent to clients, as their interface to the VSM is unaffected.

VSM detection of resources is automatic; there are no complicated configuration files to maintain, although finer-grained control is possible if desired. Further, it supports dynamically changing the infrastructure during a scenario. EDGE instances can be added or removed as resource demands shift, and the VSM will automatically detect these changes. New clients and cameras can be added and readily used without modifying or restarting the VSM.

The VSM is robust to failure and external actors. The VSM itself is mostly stateless, querying information from each EDGE instance when servicing client requests. This has many advantages:

* The order in which the VSM is started relative to EDGE instances is irrelevant.
* Should the VSM crash, it can be restarted without restarting anything else.
* Clients that don't know about the VSM can still participate.
* Other actors can command EDGE instances to change cameras and the VSM will detect and adjust for it.

# How Does It Work?
The VSM includes a web server and uses standard HTTP to communicate with clients, making it very easy to write a VSM client. If your use case is simple, you may not need to write your own client at all; the VSM works with normal web browsers. A client requests a camera by sending an HTTP `GET` to the VSM, which maintains a unique URL for each camera. These addresses can be coded directly into the client, or the client can request a list from the VSM. The VSM then surveys all EDGE instances to decide how to service the request according to the following algorithm: 

[[uploads/algorithm.png]]

# How Do I Use It?

## System Requirements
* Python 2.7

The Video Stream Manager must have access to a Zeroconf service on it's machine. Common implementations are Avahi on Linux and Bonjour on Mac. This is how the VSM automatically discovers instances of EDGE. EDGE instances must also have a Zeroconf service running on their machines. This is how they advertise their existence to the VSM.

For instance, on Linux:

```bash
sudo /sbin/avahi-daemon -D
```

Note that Avahi's [`disallow-other-stacks`](https://linux.die.net/man/5/avahi-daemon.conf) option must be set to `no` (the default), or the VSM will be unable to bind to the mDNS port and will report something along the lines of "address already in use".
## EDGE Requirements
Versions of EDGE 2.4.1 or earlier need a tweak to their `gui/web_commanding_server.tcl` to expose some information. The quick and easy way is to replace it with [this file](https://esgl-gitlab.jsc.nasa.gov/VSM/vsm/blob/master/web_commanding_server.tcl). The slower but more correct way is to put that file in your USERDATA area and modify your config file to tell EDGE to load that one instead of the stock version. Take the easy path.

Versions of EDGE that do not expose the necessary information will be listed as "unsupported" on the VSM's status page.

EDGE is not open source, so the above file is hosted on NASA JSC's ESGL server. If you have EDGE but no ESGL account, I can email you the file instead.

## How to Run
```bash
vsm.py [config_file]
```

## Configuration File
Configuration files are optional, written in JSON, and support the following fields:
* `port:` The port on which the VSM's HTTP server runs, over which clients can request video streams. Defaults to `12345`.
* `blacklist:` A list of machine names or ip-addresses whose EDGE instances will not be used to service client requests. Ignored if `whitelist` is present.
* `whitelist:` A list of machine names or ip-addresses whose EDGE instances are exclusively used to service client requests. Specifying a whitelist effectively blacklists all other machines. Defaults to `localhost` if no `blacklist` is specified.
* `log_file:` The location to which events are logged. Defaults to `log.txt` in the VSM's root directory.

`whitelist` and `blacklist` may be single strings (enclosed in `""`) or comma-separated lists (enclosed in `[]`) of strings. See [example_config.json](../blob/master/example_config.json) for an example. The default behavior in the absence of both `blacklist` and `whitelist` is to use EDGE instances only on `localhost`. This is so that an unconfigured VSM won't affect EDGE instances on other users' machines in a lab environment. If you're on an isolated network where you control all the machines (or just want to mess with your coworkers), you can use all discovered EDGE instances by specifying an empty `blacklist`.

## Accessing Via a Browser
You can use a browser to view the VSM's state and connect to video streams by pointing it to the VSM's address. The default, for example, is `127.0.0.1:12345`.

## Writing Your Own Client
Example clients can be found [here](../blob/master/example_clients).
