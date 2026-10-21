# MikroTik DHCP Configurations

Project Overview: GNS3 MikroTik RB4011 Core Lab
Architecture: A virtualized GNS3 network topology consisting of an upstream cloud gateway connection, a core MikroTik router, an unmanaged/managed Layer 2 switch, and two virtual test client hosts (VPCS).

Network Components:

Cloud1: Represents the external bridge to the host machine or internet connection.

MikroTikRB4011-1: Acts as the primary Layer 3 edge router responsible for routing, NAT masquerading, DHCP allocation, and firewall policy enforcement.

Switch1: Acts as the intermediate L2 switching layer connecting the router to downstream end devices.

PC1 & PC2 (VPCS): Lightweight virtual machines used to test client-side connectivity, DHCP leases, ping latency, and inter-subnet routing.

Primary Use Case: Ideal for practicing foundational router configurations, bridging interfaces, setting up DHCP servers, and testing basic client-to-gateway IP reachability in a virtualized lab environment.
