# Vertical scaling (scaling up or down)

Vertical scaling involves increasing or decreasing the computing capacity of an existing resource.
For example, the company could resize a virtual machine from 2 CPUs and 4 GB of RAM to 4 CPUs and 8 GB of RAM.
Vertical scaling can be useful for workloads that require more processing power or memory.
However, resizing certain resources may require restarting or reallocating them, which could result in downtime.

# Horizontal scaling (scaling out or in)

Horizontal scaling involves increasing or decreasing the number of instances running an application.
For example, instead of increasing the capacity of one server, the company could deploy additional application instances and distribute customer requests across them using a load balancer.
If one instance becomes unavailable, traffic can be directed to other healthy instances, provided the architecture is appropriately configured.
For the fintech company's seasonal workload, horizontal scaling would be worth considering.
Using Azure Virtual Machine Scale Sets or another suitable scalable compute service, the company could configure scaling rules based on workload demand.
For example:
•	During normal periods, the application operates with a baseline number of instances.
•	As customer requests or resource utilization increase, additional instances are provisioned.
•	When demand decreases, excess instances are removed while maintaining the minimum capacity required.
This approach is known as autoscaling.
However, horizontal scaling alone does not guarantee reliability. The application, database, networking and load-balancing components must also be designed to support redundancy.
