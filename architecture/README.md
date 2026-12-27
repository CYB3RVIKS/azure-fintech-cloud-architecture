# Azure Fintech Cloud Architecture

A conceptual cloud architecture exercise exploring how a Nigerian fintech startup could move from traditional on-premises infrastructure to Microsoft Azure.

## Project overview

This project examines how cloud computing can address infrastructure challenges such as high upfront costs, seasonal workload fluctuations, resource underutilization and application downtime.

## Business scenario

A growing fintech startup currently operates using physical servers hosted within its office.

The company experiences:

- High upfront infrastructure expenditure.
- Increased traffic during festive periods.
- Application disruptions during peak workloads.
- Underutilized servers during normal business periods.

## Objectives

- Recommend an appropriate cloud deployment model.
- Compare CapEx and OpEx.
- Design a scalable computing strategy.
- Explore high availability and redundancy.
- Identify potential cloud security and financial risks.

## Proposed architecture

![Proposed Azure architecture](fintech-cloud-architecture.png)

The proposed conceptual design includes:

- Multiple application instances.
- Traffic distribution through load balancing.
- Horizontal scaling.
- Private database access.
- Identity and access management.
- Cost and resource monitoring.

## Azure concepts explored

| Concept | Application |
|---|---|
| Public cloud | Infrastructure deployment |
| Consumption-based pricing | Flexible expenditure |
| Horizontal scaling | Handling seasonal demand |
| Load balancing | Traffic distribution |
| Availability zones | Reducing zonal failure impact |
| RBAC | Access management |
| Cost Management | Monitoring expenditure |

## Key considerations

- Shared responsibility.
- Resource right-sizing.
- Autoscaling.
- Redundancy.
- Financial governance.
- Security and regulatory requirements.

## Project status

Conceptual architecture and technical analysis. No live Azure resources have been deployed as part of this exercise.

## Key takeaway

Cloud migration is not simply a change in where infrastructure is hosted. It requires deliberate decisions about scalability, reliability, security and cost.

## References

Microsoft Learn — https://learn.microsoft.com/training/
