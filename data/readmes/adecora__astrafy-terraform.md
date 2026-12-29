# THC: Provision GCP Infrastructure with Terraform

This project uses Terraform to provision Google Cloud resources for a data warehouse.

- [x] Create a new Google Cloud project.
- [x] Provision a service account with the necessary BigQuery permissions.
- [x] Create the BigQuery datasets for staging and data marts.

## Requirements

- GCP account
- [Terraform](https://developer.hashicorp.com/terraform/downloads)
- [Google Cloud CLI](https://cloud.google.com/sdk/docs/install)

## Agent Skills

The project includes agent skills under `.agents/skills/`:

- `google-cicd-terraform` ([Google skills](https://skills.sh/google/skills/google-cicd-terraform)) — GCP Terraform best practices, GCS backend, least-privilege IAM, and troubleshooting.
- `terraform-style-guide` ([Hashicorp agent skills](https://skills.sh/hashicorp/agent-skills/terraform-style-guide)) — HashiCorp's official HCL style conventions.

They are tracked in `skills-lock.json`. Install or restore them with:

```bash
npx skills install
```

## Setup

Before making any resources we need to authenticate with Google Cloud using Application Default Credentials (ADC):

```bash
gcloud auth application-default login
```

We can continue with:

```bash
terraform init
terraform plan
terraform apply
```

Terraform will ask for the required variables that have not been provided. Alternatively, define them in a `terraform.tfvars` file, which Terraform loads automatically.

Once everything is up we can go to the [Google Cloud Console](https://console.cloud.google.com/welcome).

A JSON key is created for the `dbt-user` service account and exposed through the sensitive `dbt_service_account_keyfile` output. Retrieve it with:

```bash
terraform output -raw dbt_service_account_keyfile > dbt-user-keyfile.json
```

Alternatively, to avoid long-lived keys, use ADC impersonation or Workload Identity Federation.

To remove the provisioned resources:

```bash
terraform destroy
```

## Demo

Watch the [Terraform demo](https://drive.google.com/file/d/1iFNbbCl_Mxlz_jFRExCZeIQxG7LCR7lO/view?usp=drive_link).

## References

- [Terraform Google Provider](https://registry.terraform.io/providers/hashicorp/google/latest/docs)
- [dbt and BigQuery](https://docs.getdbt.com/guides/bigquery?step=1&version=2)

## License

MIT
