---
created: 2024-07-30T23:42:09-07:00
day: "[[2024-07-30]]"
title: Amazon Elastic Block Store
up: "[[AWS]]"
---
- SSD volumes
	- general purpose
		- `gp2`
		- `gp3`
	- IOPS optimized
		- `io1`
		- `io2`
- HDD volumes
	- throughput optimized
		- `st1`
	- cold, low cost
		- `sc1`
## General Purpose SSD (gp2)

- burst balance
	- https://en.wikipedia.org/wiki/Token_bucket
	- credit pays for 1 I/O operation
	- cap of 5.4 million credits
	- credits replenish at rate of `3 * <volume size>` per second
	- can spend at up to 3,000 per second per volume
## Resources

- https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AmazonEBS.html
- https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-volume-types.html
- https://aws.amazon.com/blogs/aws/new-ssd-backed-elastic-block-storage/
- https://aws.amazon.com/blogs/aws/new-burst-balance-metric-for-ec2s-general-purpose-ssd-gp2-volumes/
-