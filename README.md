# AI381 Lab 4 — Terraform Infrastructure with Local Docker

**Course:** AI381 — Machine Learning Operations  
**Instructor:** Dr. Tariq Al-Omari  
**University:** Jordan University of Science and Technology (JUST)  
**Semester:** Fall 2026/27

## 1. Overview

This project implements the Local Docker deployment path for AI381 Lab 4 using Terraform.

Terraform provisions and manages the infrastructure required to run the machine learning API from Lab 3 in a local Docker environment.

The deployment includes:
- A dedicated Docker network.
- A pinned Lab 3 application image.
- A Docker container managed by Terraform.
- Configurable memory and memory-swap limits.
- Port mapping from host port 8001 to container port 8000.
- Automatic container restart using `unless-stopped`.
- Container labels identifying the owner, course, and lab.
- A health check against the `/health` endpoint.

## 2. Technologies

- Terraform >= 1.9
- Docker Engine
- Docker Terraform Provider (`kreuzwerker/docker`)
- Git and GitHub Actions
- Trivy configuration scanning
- GitHub CLI

## 3. Project Structure

```text
.
├── .github/
│   └── workflows/
│       └── terraform-local.yml
├── infra-local/
│   ├── main.tf
│   ├── outputs.tf
│   ├── variables.tf
│   ├── versions.tf
│   └── terraform.tfvars.example
├── .gitignore
└── README.md
```

## 4. Deployment

Start Docker and configure the Terraform variables.

```bash
cd infra-local
cp terraform.tfvars.example terraform.tfvars
```

Edit `terraform.tfvars` with the appropriate owner, image, image tag, and port configuration.

Initialize and validate Terraform:

```bash
terraform init
terraform fmt -check -recursive
terraform validate
terraform plan
```

Apply the configuration:

```bash
terraform apply
```

The application is exposed at:

```text
http://localhost:8001
```

Verify the health endpoint:

```bash
curl http://localhost:8001/health
```

Terraform also provides the application URL through the `app_url` output.

## 5. Continuous Integration

The GitHub Actions workflow runs on pushes and pull requests targeting `main`.

It performs:
1. Repository checkout.
2. Terraform setup.
3. Terraform formatting verification.
4. Terraform initialization.
5. Terraform validation.
6. Trivy configuration security scanning.
7. Terraform planning.
8. Terraform plan reporting on pull requests.

The workflow validates and plans infrastructure changes. It does not apply changes because the hosted GitHub runner does not have access to the local Docker daemon.

## 6. Infrastructure Drift Testing

Manual changes were made to the running Docker container to demonstrate Terraform drift detection.

The container memory limit was manually changed:

```bash
docker update --memory 300m --memory-swap 300m api-osama-lab4
```

Terraform detected the difference between the actual infrastructure and the declared configuration.

```bash
terraform plan
terraform apply
```

Terraform restored the configured memory limits.

The container deletion test was also performed:

```bash
docker rm -f api-osama-lab4
terraform plan
terraform apply
```

Terraform detected the missing container and recreated it.

## 7. Destroy and Rebuild

The infrastructure lifecycle was tested using:

```bash
time terraform destroy -auto-approve
time terraform apply -auto-approve
```

After rebuilding, the API health endpoint was verified successfully.

A final Terraform plan confirmed that the deployed infrastructure matched the configuration:

```text
No changes. Your infrastructure matches the configuration.
```

## 8. Terraform State and Sensitive Files

Local Terraform state is used for this deployment.

The following files and directories must not be committed:

- `.terraform/`
- `*.tfstate`
- `*.tfstate.*`
- `*.tfvars`
- Terraform plan files

The `.gitignore` file excludes these local artifacts.

For shared or production deployments, a remote backend with state locking should be considered.

## 9. Repository

GitHub repository:

https://github.com/Osama-Rashdan/AI381-Lab4-Terraform
