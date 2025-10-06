# Cost-Optimized Landing Zone

This repository contains a reference architecture and Terraform/Bicep code for deploying a cost-optimized Azure Landing Zone. It focuses on applying FinOps principles to cloud infrastructure by automating cost tagging, setting budgets and alerts, and leveraging autoscaling to match resources to demand.

## Features

- **Automated Tagging**: All resources are tagged according to environment (Dev/Test/Prod), cost center, application, and owner. Policies enforce tagging at deployment time.
- **Budget Alerts**: Azure Budgets are created per subscription and per resource group. Notifications are sent via email and Teams when thresholds (70%, 90%, 100%) are crossed.
- **Autoscaling Policies**: VM scale sets, AKS node pools, and App Service Plans are configured with autoscale rules based on CPU, memory, and custom metrics. This ensures resources scale down during low usage and scale up during peak times.
- **Cost Reports**: Integrates with Azure Cost Management + Power BI to provide dashboards showing spend by resource, tag, and service.
- **Infrastructure as Code**: Uses Terraform modules (and Bicep samples) to deploy the landing zone, with CI/CD pipeline for automated testing and deployment.

## Repository Structure

- `landing_zone/` – core Terraform modules for hub/spoke networking, identity, and policies.
- `cost_management/` – Terraform to set up budgets, cost alerts, and tagging policies.
- `samples/bicep/` – Example Bicep templates for common resources with tagging conventions.
- `.github/workflows/` – GitHub Actions workflows that lint, validate, and deploy the Terraform code (requires environment secrets for service principal).
- `docs/architecture.md` – Detailed architecture description with diagrams.
- `docs/finops_guidance.md` – Best practices for cost management and optimization.

## Getting Started

1. Fork this repository and clone it to your machine.
2. Review the modules under `landing_zone/` and `cost_management/` and adjust variables in `terraform.tfvars` to match your subscription IDs and naming conventions.
3. Create a service principal with adequate permissions and set the following GitHub repository secrets: `ARM_CLIENT_ID`, `ARM_CLIENT_SECRET`, `ARM_SUBSCRIPTION_ID`, and `ARM_TENANT_ID`.
4. Run `terraform init` then `terraform plan` to see the planned changes.
5. Commit and push changes. GitHub Actions will run the CI/CD pipeline to validate and deploy the landing zone.

## Documentation

- See [docs/architecture.md](docs/architecture.md) for a high-level overview of the landing zone architecture and network topology.
- See [docs/finops_guidance.md](docs/finops_guidance.md) for cost optimization strategies and how to interpret cost reports.

Contributions are welcome! Feel free to submit issues or pull requests to improve the modules or documentation.
