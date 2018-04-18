The Video Stream Manager (VSM) is a standalone application for optimizing the use of EDGE video streaming resources.

# The Problem
EDGE allows an unlimited number of cameras to be defined, supporting views from every conceivable position and orientation. These cameras can be streamed to multiple clients, but only if the camera is being rendered by an instance of EDGE. The more cameras you want to render simultaneously, the more instances of EDGE you need. The more instances of EDGE you need, the more hardware resources you need. Hardware (and the time required to configure it) is expensive. No one can afford to render an infinite number of cameras. Therefore, given a limited pool of resources, we would like to allocate them such that we:

* Maximize the number of independent simultaneous clients we can support.
* Maximize the number of cameras available to clients.

To date, there have been two approaches, which each have their shortfalls.

# Camera-Based Approach
In a camera-based approach, each instance of EDGE is dedicated to a single camera that never changes.


This allows an unlimited number of clients to view each camera, but *only* the cameras that have been pre-selected to be rendered.