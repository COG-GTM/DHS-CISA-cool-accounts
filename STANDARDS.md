# Standards Documentation #

This document describes the standards enforced in the COOL accounts repository.
It covers markdown linting, Terraform formatting, pre-commit hooks, and CI/CD
pipeline checks.

## Overview ##

The COOL accounts repository enforces consistent code quality and documentation
standards through automated tooling. These standards ensure maintainability,
readability, and security across the codebase.

## Markdown Standards ##

Markdown files are linted using [markdownlint](https://github.com/DavidAnson/markdownlint)
with configuration defined in `.mdl_config.yaml`.

### Configuration ###

The following rules are enforced:

| Rule | Setting | Description |
|------|---------|-------------|
| MD003 | atx_closed | Use ATX-closed style headers (`## Header ##`) |
| MD004 | dash | Use dashes for unordered lists |
| MD013 | code_blocks: false, tables: false | Line length not enforced in code blocks or tables |
| MD024 | allow_different_nesting: true | Allow duplicate headers in different sections |
| MD029 | one | Use `1.` prefix for all ordered list items |
| MD033 | allowed: h1, img | Allow h1 and img HTML elements |
| MD035 | dash | Use dashes for horizontal rules (`---`) |
| MD046 | fenced | Use fenced code blocks |
| MD049 | asterisk | Use asterisks for emphasis |
| MD050 | asterisk | Use asterisks for strong emphasis |

### Examples ###

#### Headers ####

```markdown
# Top Level Header #

## Second Level Header ##

### Third Level Header ###
```

#### Lists ####

```markdown
Unordered list:
- Item one
- Item two
- Item three

Ordered list:
1. First item
1. Second item
1. Third item
```

#### Code Blocks ####

````markdown
```hcl
resource "aws_s3_bucket" "example" {
  bucket = "my-bucket"
}
```
````

#### Emphasis ####

```markdown
*Italic text* and **bold text**
```

## Terraform Standards ##

Terraform code is formatted and validated using the official Terraform CLI.

### Formatting ###

All Terraform files must be formatted using `terraform fmt`. The pre-commit hook
`terraform_fmt` automatically formats files on commit.

```console
terraform fmt -recursive
```

### Validation ###

Terraform configurations must pass validation:

```console
terraform validate
```

Note: Validation requires `terraform init` to be run first. For pre-commit
validation without backend credentials:

```console
terraform init -backend=false
terraform validate
```

### Naming Conventions ###

| Element | Convention | Example |
|---------|------------|---------|
| Resources | snake_case | `aws_iam_role.provisionaccount_role` |
| Variables | snake_case | `provisionaccount_role_name` |
| Outputs | snake_case | `provisionaccount_role` |
| Files | snake_case | `provisionaccount.tf` |
| IAM Roles | PascalCase | `ProvisionAccount` |
| IAM Policies | PascalCase | `AssumeAnyRoleAnywhere` |

### File Organization ###

Each account directory should contain:

- `backend.tf` - Backend configuration
- `providers.tf` - Provider configuration
- `variables.tf` - Variable definitions
- `outputs.tf` - Output definitions
- `versions.tf` - Version constraints
- `locals.tf` - Local values (if needed)
- `README.md` - Documentation

### Documentation ###

Variables and outputs must include descriptions:

```hcl
variable "aws_region" {
  type        = string
  description = "The AWS region for resource provisioning."
  default     = "us-east-1"
}

output "provisionaccount_role" {
  description = "The IAM role for provisioning resources."
  value       = module.provisionaccount.provisionaccount_role
}
```

## Pre-commit Hooks ##

The repository uses [pre-commit](https://pre-commit.com/) to enforce standards
before commits. Configuration is in `.pre-commit-config.yaml`.

### Hook Categories ###

#### General Hooks ####

| Hook | Purpose |
|------|---------|
| check-case-conflict | Detect case-insensitive filename conflicts |
| check-executables-have-shebangs | Ensure scripts have shebangs |
| check-json | Validate JSON syntax |
| check-merge-conflict | Detect merge conflict markers |
| check-toml | Validate TOML syntax |
| check-xml | Validate XML syntax |
| check-yaml | Validate YAML syntax |
| detect-aws-credentials | Prevent committing AWS credentials |
| detect-private-key | Prevent committing private keys |
| end-of-file-fixer | Ensure files end with newline |
| trailing-whitespace | Remove trailing whitespace |

#### Text File Hooks ####

| Hook | Purpose |
|------|---------|
| markdownlint | Lint markdown files |
| prettier | Format supported files |
| yamllint | Lint YAML files |

#### Python Hooks ####

| Hook | Purpose |
|------|---------|
| bandit | Security linting |
| black | Code formatting |
| flake8 | Style and error checking |
| isort | Import sorting |
| mypy | Type checking |
| pip-audit | Dependency vulnerability scanning |
| pyupgrade | Upgrade Python syntax |

#### Go Hooks ####

| Hook | Purpose |
|------|---------|
| go-build-repo-mod | Build Go modules |
| go-critic | Code analysis |
| go-imports-repo | Format imports |
| go-mod-tidy-repo | Tidy go.mod |
| go-sec-repo-mod | Security scanning |
| go-staticcheck-repo-mod | Static analysis |
| go-test-repo-mod | Run tests |
| go-vet-repo-mod | Vet code |

#### Shell Hooks ####

| Hook | Purpose |
|------|---------|
| shfmt | Format shell scripts |
| shellcheck | Lint shell scripts |

#### Infrastructure Hooks ####

| Hook | Purpose |
|------|---------|
| terraform_fmt | Format Terraform |
| terraform_validate | Validate Terraform |
| ansible-lint | Lint Ansible |
| docker-compose-check | Validate Docker Compose |
| packer_fmt | Format Packer |
| packer_validate | Validate Packer |

### Running Pre-commit ###

Install pre-commit hooks:

```console
pre-commit install
```

Run all hooks manually:

```console
pre-commit run --all-files
```

Run specific hook:

```console
pre-commit run terraform_fmt --all-files
```

## CI/CD Pipeline Checks ##

GitHub Actions workflows enforce standards on pull requests.

### Build Workflow ###

The `build.yml` workflow runs on pull requests and pushes:

1. **Environment Setup**
   - Python, Go, Packer, Terraform installation
   - Pre-commit environment setup

1. **Pre-commit Execution**
   - Runs all pre-commit hooks
   - Fails PR if any hook fails

### CodeQL Analysis ###

The `codeql-analysis.yml` workflow performs security scanning:

- Scans GitHub Actions code
- Runs on pull requests to develop
- Weekly scheduled scans

### Dependency Review ###

The `dependency-review.yml` workflow checks dependencies:

- Scans for vulnerable dependencies
- Checks license compliance
- Runs on pull requests

### Label Management ###

The `label-prs.yml` workflow auto-labels PRs:

- Labels based on changed files
- Technology labels (ansible, docker, python, terraform, etc.)
- Status labels (blocked, on hold, need info)

## YAML Standards ##

YAML files are linted using [yamllint](https://github.com/adrienverge/yamllint)
with configuration in `.yamllint`.

### Key Rules ###

- Consistent indentation (2 spaces)
- No trailing spaces
- Document start markers where appropriate
- Ansible-compatible settings

## Python Standards ##

Python code follows these standards:

### Python Formatting ###

- **black**: Code formatting with 80 character line length
- **isort**: Import sorting

### Python Linting ###

- **flake8**: Style and error checking
- **bandit**: Security linting
- **mypy**: Type checking

### Python Configuration ###

Python linting configuration is in `.flake8`:

```ini
[flake8]
max-line-length = 80
select = C,D,E,F,W,B,B950
```

## Shell Script Standards ##

Shell scripts follow these standards:

### Shell Formatting ###

- **shfmt**: Formatting with 2-space indentation
- Binary operators may start a line
- Switch cases are indented
- Redirect operators followed by space

### Shell Linting ###

- **shellcheck**: Static analysis for shell scripts

## Compliance Badges ##

Consider adding status badges to the repository README:

```markdown
[![GitHub Build Status](https://github.com/cisagov/cool-accounts/workflows/build/badge.svg)](https://github.com/cisagov/cool-accounts/actions)
[![CodeQL](https://github.com/cisagov/cool-accounts/workflows/CodeQL/badge.svg)](https://github.com/cisagov/cool-accounts/actions/workflows/codeql-analysis.yml)
```

## Enforcement ##

### Automated Enforcement ###

- Pre-commit hooks run locally before commits
- CI/CD pipelines run on pull requests
- PRs cannot be merged if checks fail

### Manual Review ###

- Code review required for all PRs
- Security review for sensitive changes
- Documentation review for significant changes

## Exceptions ##

If a standard cannot be met, document the exception:

1. Add inline comment explaining why
1. Use appropriate disable directive
1. Document in PR description
1. Get approval from maintainers

### Example Exceptions ###

```markdown
<!-- markdownlint-disable MD013 -->
This line is intentionally long because it contains a URL that cannot be broken.
<!-- markdownlint-enable MD013 -->
```

```hcl
# tflint-ignore: terraform_naming_convention
resource "aws_iam_role" "Legacy_Role_Name" {
  # Legacy role name cannot be changed without breaking existing configurations
}
```

## Contributing ##

We welcome contributions! Please see [`CONTRIBUTING.md`](CONTRIBUTING.md) for
details.

## License ##

This project is in the worldwide [public domain](LICENSE).

This project is in the public domain within the United States, and copyright and
related rights in the work worldwide are waived through the [CC0 1.0 Universal
public domain dedication](https://creativecommons.org/publicdomain/zero/1.0/).

All contributions to this project will be released under the CC0 dedication. By
submitting a pull request, you are agreeing to comply with this waiver of
copyright interest.
