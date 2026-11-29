# INFRA-1533: Explore Fargate and reflection

- jira-title:: Explore Fargate and reflection
- jira-link:: [INFRA-1533](https://wotc.atlassian.net/browse/INFRA-1533)

## Questions to Consider

- What questions do we need to ask our customer to get to the real requirements from tabletop?
- How will you find out the problem the customer is facing to understand how to solve?
- How do you define the problem space?
- Why does our customer like Fargate?
- What are the requirements of adopting Fargate?

## My concerns / questions

- What does migration from kubernetes manifests to Fargate manifests look like?
	- do they realize the amount of work involved?
- If we don't have the capacity to manage Kubernetes clusters, can we manage a Fargate cluster?
	- when does the abstraction fail?
	- we have far less organizational knowledge regarding Fargate compared to Kubernetes
	- it's much less popular, so there are fewer resources
- What are the costs
	- we have like 500 pods in the legacy TT cluster, most of which are idle.
		- Are we going to be in the same spot with idling fargate workloads?
	- how much does an idling fargate workload cost?

## References

- [[Fargate]]
- [Serverless Compute Engine – Getting Started with AWS Fargate – Amazon Web Services](https://aws.amazon.com/fargate/getting-started/?nc=sn&loc=3)
- [What is Amazon Elastic Container Service? - Amazon Elastic Container Service](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html)
	- containers defined in a "task definition"
	- "serverless"
	- integration with IAM
	- Creation of CI/CD pipeline (defined within ECS?)
		- Monitor source repo
		- build new image from source
		- push image to ECR
		- Update running services
	- support for service discovery
		- does this mean a service mesh?
		- configuring DNS like a `Service` does?
		- something else?
	- support sending container logs to CloudWatch
- [Getting started with AWS Fargate using Amazon EKS - Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/fargate-getting-started.html)
	- Prerequisite: an existing EKS cluster
	- **Non-managed node groups** must be manually configured to use the security group of the cluster
		- Fargate runs pods using the cluster security group of the cluster they are associated with
		- Managed node groups on the cluster are automatically configured to run as this group
		- Not doing this means, Fargate pods will not be able to communicate with the non-Fargate pods
	- Fargate pod execution role
	- Fargate Profile
		- can target specific namespaces
		- `eksctl` flag `--fargate` creates a profile for
			- `kube-system`
			- `default`
- [Containers on AWS Overview: ECS | EKS | Fargate | ECR - YouTube](https://www.youtube.com/watch?v=AYAh6YDXuho)
	- This video seems to setup a weird default behavior: deploying containers to EC2 instances running docker
		- This is to setup the need for some kind of orchestration tool e.g.
			- Kubernetes
			- Docker Swarm
			- Mesos
			- Hashicorp Nomad
			- Amazon Elastic Container Service
	- EKS
		- replication of "Master Nodes" across AZs in a region
		- "compute fleet" of worker nodes
			- self-managed with EC2 instances
			- semi-managed with Node Groups
			- fully-managed with Fargate
	- ECS
		- Agent to communicate with control plane
		- control plane managed by AWS but is free
	- Fargate
		- the nodes are also managed by AWS
		- alternative to EC2 instances
			- use Fargate, and Fargate will run your container, and manage provisioning of infra needed to run those
		- do not need to provision infra beforehand
		- pricing based on how long the container runs