# Proposed Azure Architecture

The diagram illustrates a conceptual architecture for the fintech startup's application.

Customers access the application through a public entry point responsible for receiving and distributing incoming requests.

The application runs across multiple compute instances, allowing workloads to be distributed rather than depending on a single instance.

As customer demand increases, additional application instances could be provisioned through an appropriate autoscaling mechanism. When demand decreases, excess capacity could be removed while maintaining the minimum required number of instances.

The application instances communicate with a private database whose network access is restricted.

Supporting services such as Azure Monitor, Azure RBAC and Azure Cost Management help the organization monitor resource utilization, manage access permissions and control expenditure.

This is a conceptual design. The final selection and configuration of Azure services would depend on the application's technical requirements, security requirements and availability objectives.
