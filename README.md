# MULTI-AS


![Two tier spine leaf topology](https://github.com/Marc-Gerald-Sahagun/clab-multi-as/blob/4dabcebef85aba2b6a21267822350660bf6c4e56/graph.png)


## Design

Each AS has the same layout, and AS 2 mirrors AS 1 with a 2 in the node names.

1. Border router: `asbr1-1` speaks eBGP to the other AS and acts as the DHCP server for its AS.
2. Interior routers: `r1-1` and `r1-2` form a VRRP pair. `r1-1` is the master (priority 110) and `r1-2` is the backup (priority 90).
3. Switches: `sw1-1`, `sw1-2` and `sw1-3` form a triangle, so spanning tree has a loop to resolve. They run MSTP.
4. Hosts: `host1-1`, `host1-2` and `host1-3`, one on each VLAN.
