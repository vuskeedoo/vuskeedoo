# Kevin Vu

**Cloud Infrastructure Engineer** · AWS · Terraform · Kubernetes

I build AWS platforms and the tooling teams use to operate them. My work focuses on how access is granted, how services scale, and how engineers decide which costs they can safely remove.

## Two views of one AWS platform

| [AWS Organizations](https://github.com/vuskeedoo/aws-organizations-examples) | [Infrastructure platform](https://github.com/vuskeedoo/aws-infrastructure-platform) |
|---|---|
| Manage account boundaries, IAM Identity Center assignments, service control policies and consolidated billing. | Run private EKS clusters, place workloads on Spot or On-Demand capacity, and provision RDS or Aurora. |
| [Review who gets access](https://github.com/vuskeedoo/aws-organizations-examples/blob/main/reports/access.md) · [Inspect the policies](https://github.com/vuskeedoo/aws-organizations-examples/blob/main/config/policies/scps.yaml) | [Compare dev, stage and prod](https://github.com/vuskeedoo/aws-infrastructure-platform/tree/main/environments) · [Explore Grafana dashboards](https://github.com/vuskeedoo/aws-infrastructure-platform/tree/main/dashboards) |

## Follow a cost decision from audit to rollout

1. **Establish the baseline.** [Review a synthetic AWS bill](https://github.com/vuskeedoo/aws-organizations-examples/blob/main/reports/audit.md) and separate shared infrastructure from resources with missing ownership.
2. **Choose what can scale down.** [Inspect the capacity rules](https://github.com/vuskeedoo/aws-infrastructure-platform/blob/main/docs/architecture.md) for a customer-facing API and a queue worker that can retry interrupted work.
3. **Check the change.** [Trace the delivery pipeline](https://github.com/vuskeedoo/aws-infrastructure-platform/blob/main/.github/workflows/pipeline.yml) through parallel checks, automatic dev deployment and approval gates for stage and prod.
4. **Investigate a regression.** [Follow the operations runbook](https://github.com/vuskeedoo/aws-infrastructure-platform/blob/main/docs/operations.md) from a growing queue to pod events, node capacity and database pressure.

Both projects use fictional accounts, provider-mocked Terraform plans and Python tests. You can review the examples without AWS credentials. Live deployment is disabled by default.
