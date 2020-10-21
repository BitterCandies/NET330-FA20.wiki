For each router, add its directly connected networks.

In the lab, for example, the Data Center router was connected to the East Wing Router, the West Wing Router, and the Border Router.

In `(config)#`, type `router ospf 1`. It will enter `(config-router)#`. Next, add the connected networks.

`network 10.10.1.0 0.0.0.255 area 0` *the 0.0.0.255 is the wildcard mask I used (refer to slideshow). But the wildcard mask should be switched 1's and 0's from the netmask.

`network 10.10.1.20 0.0.0.255 area 0` and then `network 10.10.1.32 0.0.0.255 area 0`.

Do this for every router that requires it. Voila, routers are connected ;)

### For MD5 ospf authentication, add the following:

For _each interface_ on **each router**:

`ip ospf message-digest-key 1 md5 {password}` *password example: net330

Under `(config-router)#` (via `router ospf 1` which should already be set up):

`area 0 authentication message-digest`