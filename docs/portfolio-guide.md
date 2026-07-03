# Cloud Monitoring Platform: Complete Portfolio Guide

This document explains the project from design to operations. It can be used to prepare for interviews, write a LinkedIn post, or walk a recruiter through the repository.

## Executive summary

Cloud Monitoring Platform is a production-inspired observability platform deployed on Microsoft Azure. Terraform provisions the cloud infrastructure, GitHub Actions validates and deploys it through OpenID Connect (OIDC), and an Ubuntu VM runs Node Exporter, Prometheus, Alertmanager, and Grafana.

The platform collects host metrics, presents them through a provisioned dashboard, evaluates operational alert rules, and routes firing alerts to Alertmanager. Email routing is provided as an optional secret-backed extension; the local alert pipeline was tested without committing credentials.

The design deliberately uses one VM to keep portfolio costs controlled. This is not presented as highly available production infrastructure. Instead, the repository explains the tradeoff and provides a path toward a resilient architecture.

## What the project demonstrates

- Azure networking, compute, identity, and storage
- modular and environment-oriented Terraform
- remote Terraform state
- passwordless GitHub Actions authentication with OIDC
- reviewed plan and protected apply workflows
- Ubuntu administration and host firewall management
- Prometheus metric collection and PromQL
- Grafana provisioning as code
- actionable alert rules and Alertmanager routing
- least-privilege RBAC
- incident response and operational documentation

## Architecture and data flow

```text
Developer
   |
   | git push / manual protected deployment
   v
GitHub Actions -- OIDC --> Microsoft Entra ID
   |
   | Terraform plan and approved apply
   v
Azure resource group
   |-- virtual network and subnet
   |-- network security group
   |-- public IP and network interface
   `-- Ubuntu virtual machine
          |
          |-- Node Exporter (host metrics)
          |        |
          |        v
          |-- Prometheus (scrape, store, evaluate rules)
          |        |                     |
          |        v                     v
          |-- Grafana              Alertmanager
          |   (dashboards)          (route alerts)
          |
          `-- UFW and unattended security upgrades
```

Node Exporter exposes Linux host metrics. Prometheus scrapes Node Exporter and its own health endpoint, stores time-series data, and evaluates alert rules. Grafana queries Prometheus to render the infrastructure dashboard. Prometheus sends firing alerts to Alertmanager, where grouping and routing are applied.

## Infrastructure decisions

### Modular Terraform

Networking and compute are separate reusable modules. The `dev` environment composes them and supplies environment-specific values. This makes the components easier to test, review, and reuse when another environment or cloud implementation is added.

Variables define the module contracts, outputs expose only useful values, and provider/version constraints make deployments repeatable. State is stored remotely in Azure Storage instead of a developer laptop.

### GitHub Actions owns deployment

Local Terraform apply is prohibited by project convention. Pull requests and pushes validate formatting and configuration, while the apply workflow creates a saved plan and pauses at the protected `dev` environment.

OIDC removes long-lived Azure client secrets from GitHub. Separate planning and applying identities reduce the blast radius. The apply identity was temporarily broader during bootstrap, then reduced to Contributor on the workload resource group plus access to the state container.

### Single VM

A single VM minimizes cost and keeps the learning scope understandable. It also creates a single point of failure. A production evolution would separate components, add redundant replicas, use managed disks and backups appropriately, and place access behind private networking.

### Cloud-agnostic boundaries

Azure resources live in Terraform modules, while Prometheus rules, Grafana dashboards, Alertmanager routing, Linux scripts, and operational concepts remain portable. An AWS phase can replace the infrastructure layer without redesigning the observability model.

## Monitoring design

The dashboard covers:

- CPU usage and trend
- memory usage and trend
- root and mounted filesystem usage
- system load over 1, 5, and 15 minutes
- network receive and transmit throughput
- uptime

The alert rules cover:

- CPU above 80%
- memory above 80%
- filesystem usage above 85%
- Node Exporter unavailable
- Prometheus self-scrape failure

Threshold alerts use a `for` duration to avoid notifying on harmless short spikes. Availability alerts distinguish a failed exporter from a complete Prometheus outage. Prometheus cannot report its own total outage, so a production system needs an external observer or synthetic probe.

## Security model

- SSH and Grafana are restricted to the administrator's current `/32` at the Azure NSG.
- UFW provides a second host-level firewall layer.
- Node Exporter, Prometheus, and Alertmanager listen only on loopback.
- SSH password authentication is disabled.
- Terraform state and secrets are excluded from Git.
- GitHub Actions authenticates to Azure with short-lived OIDC tokens.
- Deployment permissions are scoped to the workload resource group and state storage.
- SMTP credentials are intentionally absent from the repository.

The direct HTTP Grafana endpoint is acceptable only as a constrained portfolio convenience. The next security step would be TLS plus private access through a VPN, private network, Tailscale, or Azure Bastion.

## Reliability and operational practices

Bootstrap scripts are designed to be rerunnable. Services are managed with systemd and configured to start after reboot. Prometheus retention is bounded to control disk growth. UFW defaults to deny incoming connections, and unattended upgrades reduce exposure to known package vulnerabilities.

The repository includes runbooks for deployment, service checks, CIDR rotation, troubleshooting, and incident treatment. Configuration validation runs in CI using Terraform tooling, shell checks, Prometheus tools, Alertmanager tools, JSON validation, and YAML parsing.

## Incidents and lessons learned

### Regional capacity is dynamic

East US and East US 2 rejected multiple VM SKU or zone combinations despite those SKUs being listed for the region. The deployment moved to Central US and used a supported allocation.

Lesson: regional catalogue availability does not guarantee live capacity. Infrastructure pipelines must be safely rerunnable, and region/SKU fallback should be a planned operational decision.

### Resource group locations are immutable

Changing a resource group's location is not an in-place update. Region-specific resource-group naming allowed a clean replacement during the fallback.

Lesson: understand provider lifecycle behavior before changing foundational resources.

### Public `/32` addresses drift

The administrator's ISP changed the public address several times. Azure correctly blocked SSH and Grafana when the source no longer matched the NSG. Access was restored by updating the GitHub variable and running the protected Terraform workflow.

Lesson: a timeout can be evidence that security controls work. Stable private access is preferable for a long-lived platform.

### Layered firewalls require layered diagnosis

After the NSG was corrected, Grafana remained inaccessible because UFW still allowed an older address. Both controls had to agree.

Lesson: troubleshoot from client identity through cloud firewall, host firewall, listening socket, service health, and HTTP response. Do not stop after finding the first plausible cause.

### Structured values and shell quoting matter

PowerShell stripped quotes from a JSON list passed to a GitHub variable. Terraform rejected the malformed value during planning, preventing a bad apply. Updating through GitHub's JSON API preserved the value correctly.

Lesson: verify values at system boundaries, especially when structured data crosses shells and CLIs.

### Deployment success is not service readiness

A successful Terraform run proved that Azure resources existed, not that monitoring services were healthy. The platform was verified with SSH, systemd, local health endpoints, Prometheus targets, alert rules, Alertmanager queries, and Grafana APIs.

Lesson: infrastructure completion and application readiness are separate signals.

### Alert rules must be tested

Rules were checked with Prometheus tooling, loaded into the running server, and exercised with synthetic failures. Alertmanager ingestion and resolution were also verified.

Lesson: a configuration file in Git is not operational evidence until the running system accepts and exercises it.

### CI validators have their own failure semantics

A Grafana JSON validation step failed because of how `jq --exit-status empty` behaves, not because the dashboard JSON was invalid. The wrapper command was corrected.

Lesson: diagnose CI tooling itself before concluding that the artifact is broken.

### Bootstrap privilege must be temporary

The apply identity initially needed broader permissions to create the resource group. After bootstrap, subscription-wide Contributor was removed and a protected apply proved the reduced permissions still worked.

Lesson: least privilege is a lifecycle—grant temporarily, reduce deliberately, and verify afterward.

## Cost explanation

The primary recurring cost is the Azure VM, followed by its managed OS disk and public IPv4 address. Virtual networks, subnets, NSGs, and low-volume monitoring traffic generally contribute little or no direct cost compared with compute.

Costs vary by region, VM runtime, disk type, outbound data, and Azure pricing changes. For a portfolio environment, stop or deallocate the VM when it is not being demonstrated and use Azure Cost Management budgets. Deallocating compute reduces VM charges, but disks and some networking resources may continue to incur charges.

## Known limitations and production evolution

- Replace the single VM with redundant component replicas.
- Add TLS and stable private administrative access.
- Add an external probe for total Prometheus or VM failure.
- Store runtime secrets in Azure Key Vault.
- Add backups and tested restore procedures.
- Add centralized logs and distributed tracing.
- Add staging and production environments with promotion controls.
- Add an AWS implementation while reusing observability assets.

These limitations are documented design tradeoffs, not hidden claims.

## Final result

The project is complete for portfolio and recruiter review. SMTP delivery, TLS, private access, high availability, and AWS expansion are optional future enhancements rather than missing core evidence.
