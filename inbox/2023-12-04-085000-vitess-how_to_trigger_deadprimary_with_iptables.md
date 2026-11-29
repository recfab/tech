---
created: 2023-12-04T08:50:52
title: Vitess - How to trigger DeadPrimary with iptables
tags:
  - HubSpot
aliases:
---
Install iptables with 

```
sudo yum install -y iptables18-static
```

and call it from `sudo /opt/iptables18-static/bin/iptables

Exec into a **privileged container** using `kush pod -c container --privileged`, then do this

```
sudo /opt/iptables18-static/bin/iptables -I INPUT -j DROP; sudo /opt/iptables18-static/bin/iptables -I OUTPUT -j DROP
```

```
mysql -e 'flush binary logs'
```

```
sudo /opt/iptables18-static/bin/iptables -D INPUT -j DROP; sudo /opt/iptables18-static/bin/iptables -D OUTPUT -j DROP
```

## Related

- [[Vitess]]
	- [[DeadPrimary]]
- [[iptables]]

## References

- [netfilter/iptables project homepage - The netfilter.org "iptables" project](https://www.netfilter.org/projects/iptables/index.html)
