This guide covers how to deploy the Teztnets platform on a fresh Google Cloud Project.

# Design

* **infrastructure as code** with Pulumi: everything can be spun up with code only
* **two nested repos**: one private repo to deploy the cluster, node, and infra charts, one open-soure repo to describe the infrastructure externally. See [best practices](https://www.pulumi.com/blog/iac-recommended-practices-structuring-pulumi-projects/)
* **portable**:
  * in-cluster nginx rather than Google Application Load Balancer
  * in-cluster management of the teztnets.xyz DNS zone
  * in-cluster cert-manager + letsencrypt rather than Google-provisioned certificates
  * in-cluster monitoring with prometheus operator
  * this allows for an easy move to another cloud provider when requested.
* **chart-centric**: most of the infra is siloed in helm charts and defined in yaml files. These yaml files are committed in the repo
  * the most important charts are custom built in [tezos-k8s](https://tezos-k8s.xyz)

# Prerequisites

Install the following:

* **Gcloud CLI**: [Download Gcloud CLI](https://cloud.google.com/sdk/docs/install)
* **kubectl**: [Download kubectl](https://kubernetes.io/docs/tasks/tools/)
* **k9s**: [Download k9s](https://github.com/derailed/k9s/releases)
* **Pulumi CLI**: [Download Pulumi CLI](https://www.pulumi.com/docs/get-started/install/)

# How to deploy

1. [Deploy the Base Infrastructure Stack](deploy-the-base-infrastructure-stack/)
2. [Deploy the Teztnets Infrastructure Stack](deploy-the-teztnets-infrastructure-stack/)
3. [Deploy the Teztnets Website](teztnets-site/)

