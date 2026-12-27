# How High Availability Reduces the Risk of Downtime

Availability is an important security and reliability principle.

An application is useful only if authorized users can access it when needed. For a fintech company, prolonged downtime could affect customer transactions, trust and business operations.

High availability aims to reduce the likelihood and impact of service disruptions by designing systems with redundancy and minimizing single points of failure.

In Azure, the company could consider:
-	Deploying multiple application instances.
-	Distributing instances across availability zones where supported.
-	Using a load balancer to distribute traffic.
-	Monitoring application health.
-	Configuring appropriate database redundancy.

For example, if one application instance becomes unhealthy, a properly configured load balancer can redirect requests to other healthy instances.

Availability zones can provide additional protection against failures within a particular zone.

A multi-region architecture could also be considered if the company's availability and disaster recovery requirements justify the additional complexity and cost.

However, moving to Azure does not automatically make an application highly available.

Microsoft provides Service Level Agreements (SLAs) for supported services and configurations, but the company's overall application availability also depends on its architecture, dependencies and operational practices.
