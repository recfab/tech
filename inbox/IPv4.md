%%
up:: [[Network Engineering]]
%%
# IPv4


- allows for 2^32^ addresses (~4.3 billion)
- ## Subnets
	- The initial octets specify the network, while the remaining octets specify the host.
	- Private subnet
		- means the default route is a NAT Gateway
		- the snet will be the public IP of the NAT Gateway
	- Public subnet
		- means the default route is an Internet Gateway
- "snet" = "source network"
- "dnet" = "destination network"
## The Math

- [ip - How do you calculate the prefix, network, subnet, and host numbers? - Network Engineering Stack Exchange - Answer Part 1 of 2: IPv4 Math](https://networkengineering.stackexchange.com/a/53994)
- [ip - How do you calculate the prefix, network, subnet, and host numbers? - Network Engineering Stack Exchange - Answer Part 2 of 2: Subnet IPv4 Networks](https://networkengineering.stackexchange.com/a/53995)

- ## Classes
	- There are 5 classes of IPv4 address: A, B, C, D, E
## Special Addresses

- `127.0.0.1`: loopback, i.e. localhost

### Private networks
- `10.0.0.1` - `10.255.255.255`
- `172.16.0.0` - `172.31.255.255`
- `192.168.0.0` - `192.168.255.255`

## Further reading

- <https://en.wikipedia.org/wiki/OSI_model>
- <https://en.wikipedia.org/wiki/IP_address>
- <https://en.wikipedia.org/wiki/Subnetwork>
- <https://en.wikipedia.org/wiki/Classful_network>
- <https://en.wikipedia.org/wiki/Network_address_translation> 
- <https://learningnetwork.cisco.com/s/> 
- <https://www.reddit.com/r/networking/>
- <https://www.amazon.com/CCNA-200-301-Official-Guide-Library/dp/1587147149/ref=sr_1_3?keywords=ccna&qid=1580854600&sr=8-3>
- <https://mycomputernotes.com/ipv4-addressing-and-subnetting/> 

## References

- <https://www.paessler.com/it-explained/ip-address>
- 
## Types of networks

```mermaid
graph LR
a((1))
a --> b((2))
b --> c((3))
c --> d((4))
d --> e((5))
e --> f((6))
f --> a
```

```plantuml
title Ring Network
!theme materia

circle 1
circle 2
circle 3
circle 4
circle 5
circle 6

1 - 2
2 - 3
3 - 4
4 - 5
5 - 6
6 - 1
```

```plantuml
title Star Network
!theme materia

circle hub
circle 1
circle 2
circle 3
circle 4
circle 5

hub -u- 1
hub -r- 2
hub -d- 3
hub -d- 4
hub -l- 5
```

```plantuml
title Fully Connected Network
!theme materia

circle 1
circle 2
circle 3
circle 4
circle 5
circle 6

1 -- 2
1 -- 3
1 -- 4
1 -- 5
1 -- 6

2 -- 3
2 -- 4
2 -- 5
2 -- 6

3 -- 4
3 -- 5
3 -- 6

4 -- 5
4 -- 6

5 -- 6

6 -- 1
```
