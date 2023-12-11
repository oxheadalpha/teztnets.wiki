This guide covers how to deploy the Teztnets platform on a fresh Google Cloud Project.

# Design

* **infrastructure as code** with Pulumi: everything can be spun up with code only
* **two nested repos**: one private repo to deploy the cluster, node, and infra charts, one open-soure repo to describe the infrastructure externally. See [best practices](https://www.pulumi.com/blog/iac-recommended-practices-structuring-pulumi-projects/)
* **portable**:
  * in-cluster nginx rather than Google Application Load Balancer
  * in-cluster management of the teztnets.xyz DNS zone
  * in-cluster cert-manager + letsencrypt rather than Google-provisioned certificates
  * this allows for an easy move to another cloud provider when requested.
  * in-cluster monitoring with prometheus operator

# How to deploy

## Prerequisites

Install the following:

* Gcloud CLI
* kubectl
* k9s (tool to visualize the cluster)
* pulumi

You need:
* a private repository on Github `teztnets-infra`
* a pulumi organization to collaborate on the same stack

## Set up project, repo, stack

Create a new gcloud project and switch to it in the CLI:

```
gcloud config set-project <my-teztnets-project>
```

In order to deploy the infra, you need to be logged in as a user with full access to said project.

Next, you need a pulumi stack. There are two ways:

1. create a new project `pulumi new` and follow the wizard. Pick your organization and pick "typescript" as deployment type, then populate `index.ts` with the desired infrastructure. Or:
1. use the pre-existing project in this [private repo](https://github.com/tacoinfra/teztnets-infra)

We are going with method 2.

In [index.ts](https://github.com/tacoinfra/teztnets-infra/blob/main/index.ts#L9) a region and set the variables correctly for project and region:

```
const project = "tf-teztnets";
const region = "us-central1-a";
```

The `index.ts` file deploys a k8s cluster, a 2-VM node pool, 4 infrastructure charts (cert-manager, external-dns, nginx and the prometheus operator), and a service account for CI automated deployments.

## Deploy with `pulumi up`

From the `teztnets-infra repo root, issue the following:

```
npm install
pulumi up
```

Pulumi will display a preview of the infrastructure it's planning to deploy. Review and select "Yes".

> There is a challenge related to deploying a cluster with IaC, then some things inside the cluster: there are two providers, the GCP provider and the k8s provider. This means, pulumi will deploy the cluster with the GCP API, then retrieve k8s control plane credentials, and deploy the charts with the newly configured k8s provider.
> This does not always work. Specifically, you may need to run `pulumi up` twice for everything to converge.

> The infrastructure repo is meant to be deployed by humans and has no CI attached to it. This is for safety reasons.


