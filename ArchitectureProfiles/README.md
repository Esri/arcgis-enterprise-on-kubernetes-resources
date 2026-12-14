# Architecture Profiles

[Architecture profiles](https://doc.esri.com/en/arcgis-enterprise-k8s/latest/deploy/architecture-profiles.html) are a way to choose the initial level of availability and performance of ArcGIS Enterprise on Kubernetes.

The choice of [availability profile](https://doc.esri.com/en/arcgis-enterprise-k8s/latest/deploy/availability-profiles.html) affects which pods are created and the default number of replicas deployed for each pod. The choice of [performance profile](https://doc.esri.com/en/arcgis-enterprise-k8s/latest/deploy/performance-profiles.html) affects the default requests and limits set for containers in each pod.

Most pods also include a fluent-bit container for logging. Each fluent-bit container has the following requests and limits for every profile:
    
- CPU request: 0.05
- CPU limit: 0.25
- Memory request: 0.032 GiB
- Memory limit: 0.15 GiB

Two files include details for how each pod's containers are affected by the choice of architecture profile in ArcGIS Enterprise 12.2 on Kubernetes.

## deployments.csv

This file contains information about containers created by ArcGIS Enterprise on Kubernetes:

- Deployment: The name of the deployment object that controls the container's pod
- fluent-bit container: A binary value indicating whether the pod contains a fluent-bit container. 
- Default state: Whether the deployment object is started, stopped, or not included when ArcGIS Enterprise on Kubernetes is initially deployed. Also indicates whether the deployment object is only started in specific availability profiles. Stopped deployments are started when the service is started in Enterprise Manager. Deployments that are not included by default are started when you enable the corresponding functionality, such as by [registering a backup store](https://doc.esri.com/en/arcgis-enterprise-k8s/latest/administer/register-a-backup-store.html) or [enabling additional capabilities](https://doc.esri.com/en/arcgis-enterprise-k8s/latest/introduction/premium-capabilities.html).
- For each availability profile, the number of replicas for that container's pod
- Container: The name of the container
- For each performance profile, the container's default CPU request, CPU limit, Memory request, and Memory limit

## deploymentDefaults.csv

This file contains information about the templates that are used when users create their own deployment objects, such as when they publish a dedicated map service:

- Type: The type of service created by the template
- Provider: The service provider used by the template
- Mode: Whether the service will be be deployed in dedicated or shared mode
- Container: The name of the container
- For each performance profile, the container's default CPU request, CPU limit, Memory request, and Memory limit for services created from that template

Each of these templates includes a fluent-bit container.