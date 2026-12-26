# Workflow Templates Repository
This repository contains all of my Github Actions workflow templates.  
The templates in this repostiory are used in my other repositories, and not executed directly in this repository.

## terraform.yaml

Plans (and optionally applies, `apply: true`) a Terraform root module. Nothing is
backend-specific: declare a (partial) backend block in the root module and pass its
settings with `terraform_init_options`, e.g. for azurerm:

```hcl
terraform {
  backend "azurerm" {}
}
```

```yaml
jobs:
  terraform:
    uses: epichouse/github-templates/.github/workflows/terraform.yaml@main
    with:
      working_directory: terraform
      apply: ${{ github.event_name == 'workflow_dispatch' && github.event.inputs.terraform_apply == 'true' }}
      mode: ${{ github.event.inputs.terraform_mode || 'deploy' }}
      terraform_init_options: >-
        -backend-config=resource_group_name=my-rg
        -backend-config=storage_account_name=mystorage
        -backend-config=container_name=tfstate
        -backend-config=key=app/test.tfstate
        -backend-config=use_azuread_auth=true
      terraform_additional_options: -var config_path=../config/test
      deployment_name: test
    permissions:
      contents: read
      deployments: write # only needed with deployment_name
    secrets: inherit
```

| Input | Default | Description |
| --- | --- | --- |
| `working_directory` | (required) | Terraform root module directory, relative to the calling repository root |
| `terraform_init_options` | | Extra arguments for `terraform init`, typically the backend settings |
| `terraform_additional_options` | | Extra arguments for `terraform plan` |
| `apply` | `false` | Apply the plan (otherwise plan only) |
| `mode` | `deploy` | `deploy` or `destroy` |
| `environment` | | GitHub environment that gates the apply job. When set, `apply` is ignored and any plan with changes waits on the environment's protection rules |
| `deployment_name` | | Record each apply as a GitHub deployment to this environment name. Only a record: it gates nothing. Ignored when `environment` is set |
| `runs_on` | `ldn` | Runner label |

Required secrets (passed with `secrets: inherit`):

| Secret | Used for |
| --- | --- |
| `AZURE_CLIENT_ID` | Azure service principal app ID (azurerm backend/provider, if used) |
| `AZURE_CLIENT_SECRET` | Service principal secret |
| `AZURE_TENANT_ID` | Entra tenant ID |
| `AZURE_SUBSCRIPTION_ID` | Subscription holding the state storage account |
| `BW_ACCESS_TOKEN` | Bitwarden Secrets Manager machine account token |
| `BW_ORGANIZATION_ID` | Bitwarden organization ID |
| `GH_PAT_TOKEN` | Pulling the `action-runner` container image |

The Azure credentials are passed to Terraform as `ARM_*` environment variables, so don't put them in
`terraform_init_options`: backend settings given there are saved in the plan file, which is uploaded as an artifact.
