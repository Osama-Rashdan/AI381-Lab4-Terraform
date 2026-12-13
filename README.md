# AI381 Lab 4 starter module · Your Cloud as Code (Terraform)

Need an Azure account, or trouble creating one? See the page "Getting Azure access for the labs" on e-learning.

Dr. Tariq Al-Omari · AI381 Machine Learning Operations · JUST · Fall 2026/27

**Choose one path. Both earn full marks.**

- **Azure path:** copy `infra/`, `scripts/` and `.github/workflows/terraform.yml` into your Lab 3 repository. Needs an Azure subscription.
- **Local path (no cloud account):** copy `infra-local/`, `.gitignore` and `.github/workflows/terraform-local.yml`. Terraform runs your Lab 3 image on your own Docker Desktop.
The full instructions, checkpoints and rubric are on the Lab 4 page on e-learning.

| File | What it is | Your job |
|---|---|---|
| `infra/versions.tf` | Terraform and azurerm provider versions, remote state backend | Ready: read it |
| `infra/variables.tf` | Every input: names, region, image, tags, budget | Ready: read it |
| `infra/terraform.tfvars.example` | Example values | Copy to `terraform.tfvars` (not committed) and fill in |
| `infra/backend.hcl.example` | Where the state lives | Copy to `backend.hcl` after running the bootstrap script |
| `infra/main.tf` | Resource group done as an example | TODO 1–3: workspace, environment, container app |
| `infra/outputs.tf` | Outputs | TODO 4: the app URL |
| `scripts/bootstrap-state.sh` | Creates the storage account for remote state (run once) | Run it |
| `scripts/azure-oidc-setup.sh` | Creates the Entra ID app and federated credentials for GitHub OIDC | Run it, then add the three secrets |
| `.github/workflows/terraform.yml` | Workflow skeleton | TODO steps: fmt, validate, scan, plan comment, apply |

## Local path files

| File | What it is | Your job |
|---|---|---|
| `infra-local/versions.tf` | Terraform and Docker provider versions, local state | Ready: read it |
| `infra-local/variables.tf` | Every input: names, image, ports, memory, health path, Docker address | Ready: read it |
| `infra-local/terraform.tfvars.example` | Example values | Copy to `terraform.tfvars` (not committed) and fill in |
| `infra-local/main.tf` | Network done as an example | TODO 1–2: image and container |
| `infra-local/outputs.tf` | Outputs | TODO 3: the app URL |
| `.github/workflows/terraform-local.yml` | Workflow skeleton | TODO steps: fmt, validate, scan, plan comment |

## Order of work (local path)
1. Start Docker Desktop. `terraform version` (1.9 or newer).
2. `cd infra-local`, copy `terraform.tfvars.example` to `terraform.tfvars` and fill it in, then `terraform init`.
3. Complete TODO 1–3, then `terraform fmt`, `terraform validate`, `terraform plan`, `terraform apply`, and `curl` the `/health` address.
4. Complete the workflow and open a pull request with a small change to see the plan.
5. Create drift with `docker` (remove the container), detect it with `terraform plan`, fix it from Git. Destroy, rebuild, time it.

Never commit `*.tfvars` or state files.

## Order of work (Azure path)
1. `az login`, then `bash scripts/bootstrap-state.sh` and `bash scripts/azure-oidc-setup.sh <github-user>/<repo>`.
2. Fill in `terraform.tfvars` and `backend.hcl`, then `cd infra && terraform init -backend-config=backend.hcl`.
3. Complete TODO 1–4, then `terraform fmt`, `terraform validate`, `terraform plan`, `terraform apply`.
4. Complete the workflow and open a pull request with a small change to see the plan.
5. Create drift in the portal, detect it with `terraform plan`, fix it from Git. Destroy, rebuild, time it.

Protect your credit: `terraform destroy` when you finish each session. Never commit `*.tfvars`, `backend.hcl` or state files.
