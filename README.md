# autoshift-showroom-deploy

Lab environment for the **Getting to know AutoShift** Showroom workshop.

This repo is the *environment*. The lab *content* lives in
[auto-shift/autoshift-showroom](https://github.com/auto-shift/autoshift-showroom).
They are separate so that editing a module does not touch cluster RBAC, and
changing RBAC does not rebuild the guide.

## How it is deployed

RHDP's `ocp4_workload_field_content` role creates an ArgoCD Application pointing
at this chart. In AgnosticV:

```yaml
ocp4_workload_field_content_gitops_repo_url: https://github.com/auto-shift/autoshift-showroom-deploy
ocp4_workload_field_content_gitops_repo_revision: main

ocp4_workload_field_content_helm_values:
  aws:
    accessKeyId: "{{ sandbox_aws_access_key_id }}"
    secretAccessKey: "{{ sandbox_aws_secret_access_key }}"
    region: us-east-1
    baseDomain: "{{ sandbox_base_domain }}"
```

`deployer.domain` and `deployer.apiUrl` are injected by the role automatically.
Do not set them.

## What it creates

| Resource | Wave | Purpose |
|---|---|---|
| `Namespace/showroom` | 0 | Where the Showroom pod runs |
| `ClusterRoleBinding` | 0 | `cluster-admin` for the Showroom ServiceAccount |
| `Namespace/cluster-install-secrets` | 0 | Module 3 puts the `aws-creds` secret here |
| `Application/autoshift-showroom` | 1 | Deploys `showroom-single-pod`, which serves the guide |

## Why app-of-apps instead of a Helm dependency

`ocp4_workload_field_content` injects `deployer.domain` at the **top level** of
the values passed to this chart. Helm scopes a subchart's values under the
subchart's own key, and `values.yaml` cannot forward one value to another, so a
`dependencies:` entry would never see it.

Templating a child ArgoCD Application lets `templates/showroom-application.yaml`
read `.Values.deployer.domain` and pass it down explicitly. This is Pattern 1 in
the role's own README.

## Security

**The Showroom route is unauthenticated.** Anyone with the URL reaches the guide
and the terminal. With `terminal.clusterAdmin: true` (the default, and what the
lab requires) that means anyone with the URL has an admin shell on the cluster.

This is the standard RHDP model, where the GUID in the hostname is effectively
the credential. It is stated here because it is easy to miss.

AWS credentials passed through `aws.*` become Showroom `user_data`, which Antora
exposes as AsciiDoc attributes, which means they are rendered into the guide
HTML on that same unauthenticated route. Supply them from AgnosticV. Never
commit them to this repo.

Set `terminal.clusterAdmin: false` for a read-only guide with no cluster access.

## Local check

```
helm lint .
helm template autoshift-lab . --set deployer.domain=apps.test.example.com
```

Without `aws.accessKeyId` and `aws.secretAccessKey` the `user_data` block is
omitted entirely, and the guide renders the placeholder attributes from the
content repo's `antora.yml`. That is the correct behaviour for a lab ordered
without an AWS sandbox: modules 1, 2 and 4 to 9 work, and Module 3's AWS
exercises are skipped.
