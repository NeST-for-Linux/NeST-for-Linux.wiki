Here we list all the high level API provided by our tool. All the functions here are defined in `ns_helper.py`.

### create_peer (peer_name)
    Creates a peer (or a host) with the name `peer_name` and adds it to the existing topology.

### create_router (peer_name)
    Creates a router with the name `router_name` and adds it to the existing topology.

### connect (peer_name=None, router_name1=None, router_name2=None)
    Connects two namespaces (a peer with a router or two routers) and returns the created interface names.

### assign_ip (host_name, dev_name, ip_address)
    Assigns ip address `ip_address` to interface `dev_name` in host `host_name`.

### def add_route (host_name, dest_ip, next_hop_ip, via_int)
    Adds a route in the routing table of `host_name`.
    `dest_ip` is the destination ip for the route.
    `next_hop_ip` is the IP of the very next device 
    (next hop) in the route.
    `via_int` is the corresponding interface in the
    host.

### def add_traffic_control (host_name, dev_name, rate, latency):
    Add traffic control to `host_name`.
    `rate` of the bandwidth.
    `latency` of the link.