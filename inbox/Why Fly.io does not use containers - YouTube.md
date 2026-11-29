---
created: 2024-11-11T13:04:33-08:00
extracted_from: "[[2024-11-06]]"
url: https://www.youtube.com/watch?v=wVil7wG-1yg
---
# [We don't use containers, and here's why. - YouTube](https://www.youtube.com/watch?v=wVil7wG-1yg)

- Context is [[Platform as a Service]]
- [[Fly.io]] uses lightweight VMs instead of containers because **VMs provide better isolation**
- Types of isolation
	- [[chroot]] - this command says "this is your home now" but doesn't stop your executable from interacting with other processes on the system, nor does it isolate at the network level
		- privsep (Privilege Separation)
		- these kind of "jailing" techniques only really work for single tenant workloads
	- containers
		- kernel namespacing - you get a bunch of isolated things, but they all use the same underlying kernel which means if 1/100 containers exploits a bug in the kernel, all 100 are comprimised
		- usually comes with additional security measures
	- VMs get their own kernel
		- you can make VMs lightweight by using a hypervisor (e.g. Firecracker)
		- [[Fargate]] can use Firecracker
		- no emulated devices means fewer things to attack
		- [[Firecracker]] written in [[Rust]]