# Example UI Helm Chart & ArgoCD Structure

This repository contains a Helm chart and ArgoCD configuration for deploying the `example-ui` application to Kubernetes clusters using best practices for scalability, security, and maintainability.

## Structure

- **helm-base/**: Helm chart for `example-ui`.
  - `Chart.yaml`: Chart metadata.
  - `values.yaml`: Default configuration values.
  - `templates/`: Kubernetes manifests (Deployment, Service, Ingress, HPA, ExternalSecret).
- **prod-eu-west-2/**: ArgoCD and Kustomize manifests for production deployment in the `eu-west-2` region.
  - `app-of-apps/`: ArgoCD App of Apps pattern for managing multiple applications.
  - `applications/`: Individual ArgoCD applications and namespaces.
  - `system/`: System-level resources (external secrets, load balancers, monitoring).

## Usage

### Helm Chart

1. Customize `values.yaml` for your environment.
2. Install or upgrade the chart:
   ```sh
   helm upgrade --install example-ui ./helm-base -n <namespace>
   ```

### ArgoCD

1. Apply the App of Apps manifest to bootstrap all applications:
   ```sh
   kubectl apply -f prod-eu-west-2/app-of-apps/kustomization.yaml
   ```
2. Manage individual applications via their respective manifests in `applications/`.

## Features

- **ALB Ingress**: Configurable ingress for AWS ALB.
- **External Secrets**: Integration with AWS Secrets Manager.
- **HPA**: Horizontal Pod Autoscaler support.
- **Monitoring**: CloudWatch agent and metrics server manifests.

## Customization

- Update image repository and tag in `values.yaml`.
- Configure ingress host and certificate ARN.
- Set resource requests/limits and autoscaling parameters.

## Requirements

- Kubernetes >= 1.23
- Helm >= 3.0
- ArgoCD >= 2.0

## License

MIT
