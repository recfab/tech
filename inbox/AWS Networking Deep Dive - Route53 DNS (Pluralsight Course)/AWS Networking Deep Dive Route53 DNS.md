# AWS Networking Deep Dive: Route53 DNS
up:: [[Route53]]

- Health checks
- [[Route53]] does not abstract the [[DNS]] system

```mermaid
graph LR
  root["."] --> com --> example --> web
```

- root node - often represented as "."
- final trailing dot is rarely used when writing domain names
- whole tree = "domain name space"
- DNS = a distributed database
- scalable in that
	- have billions of nodes
	- not under control of single entity (name servers)
- zone = subdivisions, managed by name server
	- identify zone by domain closest to root
	- called the "origin" or "apex" of the zone
- Example
	- NS1
		- ORIGIN . (NS = "Author" of the zone)
	- NS2
		- ORIGIN .com web.example.com. NS NS3
	- NS3
		- ORIGIN example.com
		- web.example.com
	- NS4
		- ORIGIN pri. company.pri. NS NS5
	- NS5
		- ORIGIN company.pri
		- web.company.pri.
- client lookup is a recursive process
## Internet Domain Namespace

[[tld]]
- cli tool: [[nslookup]]
- regions
	- us-west-1 = california
	- us-east-1 = virginia
- CIDR
- AMI IDs are region specific
  
```mermaid
    graph LR;
  rt["Route (RT)"] --> VPC
  rt --> Subnet
  VPC --> Subnet
  SG --> VPC
```

- Reusable delegation set
	- way to use same nameservers in multiple hosted zones
- primary NS always holds most up-to-date info. usually takes &lt; 1 minute to propagate to others
- TTL = hang onto record until TTL passes
	- SOAs are permanent
	- TTL tells other nameservers how long to cache the value
## Negative caching TTL
- when get answer in negative, NS may cache the negative value answer
- originally called "default TTL"
- Advice: after creating a record, wait ~30 seconds before trying to look it up
- max value = 1 day (according to the spec)
- can lower at R53
- chaining records
	- example:
	  
	  ```text
	  A benpiper.host www.benpiper.host
	  A www.benpiper.host <IP Address>
	  ```
- wildcard records
	- `A *.benpiper.host <IP Address>`
	- useful when yo have many subdomains
## failover records & health checks

```
- HTTP - endpoint, understands HTTP
- TCP - IP:port - for checking TCP-based services, e.g. SSH
```
## Routing policy (field in HZ record set)
- **Simple Routing**
- Weighted
- Geolocation
- latency
- **Failover** (has primary and secondary record types)
- multi-value answer
- Advice: write out desired route failover plan in binary tree or outline form to make easier to understand
- if all servers are down (i.e. "unhealthy") R53 will default to primary record
- can use S3 bucket with index.html to server a nice "all servers are down" page
- name bucket like domain
	- AWS uses host headers to match bucket so must match exactly
- A record with option "alias to s3 website"
- weighted records allow very simple load balancing at DNS level
	- weighted =/= round robin
- uneven weight distribution
	- use cases
		- beefy primary hardware with smaller backup hardware
		- staggered deployments
	- percentages not always the easiest way to set weights
	- example: want east region to recieve double traffic of west
	  
	  | server    |    % |    # |
	  | --------- | ---: | ---: |
	  | web1-east |   33 |   20 |
	  | web2-east |   33 |   20 |
	  | web1-west |   16 |   10 |
	  | web2-west |   17 |   10 |
- how does a down server affect weights?
	- the down server weight is effectively zero
- combine weighted and failover records
- only need health check on primary failover, not on secondary (although you can)

## Geolocation and latency records

- route based on location the request originated
- route 53 chooses most specific record
	- close does not count. has to be exact
	- e.g. if have `Geo (USA)`, and `Geo (USA, South Carolina)`, then a request originating in VA will choose `Geo (USA)` even though VA is near SC
		- answer: `Geo (default)`
- For latency records, close _does_ count
	- latency roughly corresponds to distance

### Traffic flow policy

- expensive: $50/month/policy record
- automatically versioned
- visual editor => JSON
- adds "Geoproximity" record option/rule
	- (proximity to AWS region)

### Load balancing with multi value answer records

- can return multiple IP addresses and client gets to choose which to use
- can use health checks (which are not available for "Simple" records)
	- if check fails, R53 removes that IP from answer to the client
- multiple individual records, concat when asked by client
- last TTL entered applies to whole set

### Private hosted zones

- only resolvable inside VPC
	- can "shadow" a domain on the internet
		- e.g. can have public reach one IP and internal reach another IP
		- this is called [[Split-Brain DNS]]
- tie to VPC, rather than a region, like for public zones
- routing policies from public zones (e.g. Simple, Geo) are available in private zones but not all guaranteed to work
	- look up "defails" (my paper notes say "defails" but that seems wrong...)
- `nslookup` response `NXDOMAIN` = non existant domain
- transfer domain to R53
	- can take up to 5 days
	- may need to unlock "Transfer lock" in current registrar
	- current reg will email and auth code
	- privacy protection