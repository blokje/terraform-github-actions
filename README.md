# Terraform GitOps Repository

> [!WARNING]
> This is an example / sandbox repository. It should not be used in production without a full understanding of its functionality. This has been built as a reference example and not as an actual implementation.


This repository manages infrastructure using Terraform and leverages GitHub Actions for CI/CD to deploy to different environments.

## Project Structure

*   `.github/workflows/`: Contains GitHub Actions workflows for continuous integration and deployment.
    *   `main.yml`: Main workflow, likely for PR checks or other general tasks.
    *   `pr-checks.yml`: Workflow for running checks on pull requests.
    *   `acceptance-deploy.yml`: Deploys to the acceptance environment.
    *   `production-deploy.yml`: Deploys to the production environment.
*   `environments/`: Contains the Terraform configurations for each environment.
    *   `acceptance/`: Acceptance environment configuration.
    *   `production/`: Production environment configuration.
*   `modules/`: Contains reusable Terraform modules.
    *   `hello/`: A sample Terraform module.

## Prerequisites

*   Terraform
*   Git

## Usage

This project is designed to be used with GitHub Actions. Changes to the Terraform files in the `environments` directory will trigger deployments to the corresponding environments.

### Local Development

To work with the Terraform configurations locally, you can navigate to the desired environment directory and run the standard Terraform commands:

```bash
cd environments/acceptance
terraform init
terraform plan
terraform apply
```

## CI/CD

The CI/CD pipelines are defined in the `.github/workflows` directory.

*   **Pull Request Checks:** The `pr-checks.yml` workflow runs on every pull request to validate the Terraform code.
*   **Deployments:** The `acceptance-deploy.yml` and `production-deploy.yml` workflows handle deployments to the acceptance and production environments, respectively. These are likely triggered by merges to specific branches.

## GitHub Environment Configuration

To ensure safe deployments and proper access controls, this project uses GitHub Environments. Here's how to set them up:

### Creating Environments

1. Navigate to your repository's settings
2. Click on "Environments" in the left sidebar
3. Click "New environment"
4. Create two environments:
   - `acceptance`
   - `production`

![GitHub Environments Overview](docs/images/github-environments-overview.png)

### Configuring Environment Protection Rules

> [!IMPORTANT]
> The **Required reviewers** feature is only available for public repositories or repositories that are part of GitHub Enterprise Cloud, GitHub Enterprise Server, or GitHub Teams plans. If you're using a free plan with a private repository, this option won't be available.

#### For Production Environment:

1. Go to the `production` environment settings
2. Enable the following protection rules:
   - **Required reviewers**: Add team members or individuals who need to approve deployments
   - **Wait timer**: Consider adding a wait time (e.g., 10 minutes) before deployments
   - **Deployment branches**: Limit deployments to specific branches (e.g., `main` only)

![Production Environment Protection Rules](docs/images/production-environment-rules.png)

Configuration example:
- Required reviewers: 2 team members
- Wait timer: 10 minutes
- Deployment branches: `main`

#### For Acceptance Environment:

1. Go to the `acceptance` environment settings
2. Configure less stringent rules:
   - **Required reviewers**: Optional, but recommended for critical changes
   - **Deployment branches**: Can be more permissive (e.g., allow feature branches)

### Environment Secrets

For each environment, you can configure environment-specific secrets:

1. In the environment settings, scroll to "Environment secrets"
2. Add any necessary secrets specific to your use case

> [!NOTE]
> While you can store cloud provider credentials as secrets, it's recommended to use OpenID Connect (OIDC) for cloud authentication instead. OIDC provides a more secure, token-based approach without the need to store long-lived credentials. The implementation of OIDC is outside the scope of this example repository.

![Environment Secrets Section](docs/images/environment-secrets.png)

### Using Environments in Workflows

Our workflows already reference these environments. For example, in the production deployment workflow:

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production  # This triggers the protection rules
    steps:
      # deployment steps
```

This ensures that:
- Production deployments require approval from designated reviewers
- Secrets are only available to the appropriate environment
- Deployment history is tracked per environment

## Branch Protection Rules

To maintain code quality and ensure that all checks pass before code is merged to the main branch, configure branch protection rules:

1. Go to repository Settings > Branches
2. Under "Branch protection rules", click "Add rule"
3. Configure the following for your `main` branch:
   - ✓ **Require a pull request before merging**
     - ✓ Require approvals (recommend at least 1)
     - ✓ Dismiss stale pull request approvals when new commits are pushed
   - ✓ **Require status checks to pass before merging**
     - ✓ Require branches to be up to date before merging
       > This is crucial as it ensures the branch has the latest changes from main before merging.
       > Without this, you risk overwriting other people's changes or deploying outdated infrastructure code.
     - ✓ Add required status checks:
       - Select the `pr-checks` workflow (ensures Terraform validation passes)
   - ✓ **Do not allow bypassing the above settings**

![Branch Protection Rules](docs/images/branch-protection-rules.png)

> [!IMPORTANT]
> Branch protection rules with required status checks are available for free for public repositories. For private repositories, you need GitHub Enterprise Cloud, GitHub Enterprise Server, or GitHub Teams plan.

This configuration ensures that:
- All changes must go through pull requests
- CI checks must pass before merging
- Code review is required
- Protected branches can't be force-pushed
- Changes can't bypass the protection rules
