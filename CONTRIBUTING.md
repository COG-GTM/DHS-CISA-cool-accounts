# Welcome #

We're so glad you're thinking about contributing to this open source
project!  If you're unsure or afraid of anything, just ask or submit
the issue or pull request anyway.  The worst that can happen is that
you'll be politely asked to change something.  We appreciate any sort
of contribution, and don't want a wall of rules to get in the way of
that.

Before contributing, we encourage you to read our CONTRIBUTING policy
(you are here), our [LICENSE](LICENSE), and our [README](README.md),
all of which should be in this repository.

## Issues ##

If you want to report a bug or request a new feature, the most direct
method is to [create an
issue](https://github.com/cisagov/cool-accounts/issues) in
this repository.  We recommend that you first search through existing
issues (both open and closed) to check if your particular issue has
already been reported.  If it has then you might want to add a comment
to the existing issue.  If it hasn't then feel free to create a new
one.

## Pull requests ##

If you choose to [submit a pull
request](https://github.com/cisagov/cool-accounts/pulls), you
will notice that our continuous integration (CI) system runs a fairly
extensive set of linters and syntax checkers.  Your pull request may
fail these checks, and that's OK.  If you want you can stop there and
wait for us to make the necessary corrections to ensure your code
passes the CI checks.

If you want to make the changes yourself, or if you want to become a
regular contributor, then you will want to set up
[pre-commit](https://pre-commit.com/) on your local machine.  Once you
do that, the CI checks will run locally before you even write your
commit message.  This speeds up your development cycle considerably.

### Setting up pre-commit ###

There are a few ways to do this, but we prefer to use
[`pyenv`](https://github.com/pyenv/pyenv) and
[`pyenv-virtualenv`](https://github.com/pyenv/pyenv-virtualenv) to
create and manage a Python virtual environment specific to this
project.

We recommend using the `setup-env` script located in this repository,
as it automates the entire environment configuration process. The
dependencies required to run this script are
[GNU `getopt`](https://github.com/util-linux/util-linux/blob/master/misc-utils/getopt.1.adoc),
[`pyenv`](https://github.com/pyenv/pyenv), and [`pyenv-virtualenv`](https://github.com/pyenv/pyenv-virtualenv).
If these tools are already configured on your system, you can simply run the
following command:

```console
./setup-env
```

Otherwise, follow the steps below to manually configure your
environment.

#### Installing and using GNU `getopt`, `pyenv`, and `pyenv-virtualenv` ####

On macOS, we recommend installing [brew](https://brew.sh/).  Then
installation is as simple as `brew install gnu-getopt pyenv pyenv-virtualenv` and
adding this to your profile:

```bash
# GNU getopt must be explicitly added to the path since it is
# keg-only (https://docs.brew.sh/FAQ#what-does-keg-only-mean)
export PATH="$(brew --prefix)/opt/gnu-getopt/bin:$PATH"

# Setup pyenv
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init --path)"
eval "$(pyenv init -)"
eval "$(pyenv virtualenv-init -)"
```

For Linux, Windows Subsystem for Linux (WSL), or macOS (if you
don't want to use `brew`) you can use
[pyenv/pyenv-installer](https://github.com/pyenv/pyenv-installer) to
install the necessary tools. Before running this ensure that you have
installed the prerequisites for your platform according to the
[`pyenv` wiki
page](https://github.com/pyenv/pyenv/wiki/common-build-problems).
GNU `getopt` is included in most Linux distributions as part of the
[`util-linux`](https://github.com/util-linux/util-linux) package.

On WSL you should treat your platform as whatever Linux distribution
you've chosen to install.

Once you have installed `pyenv` you will need to add the following
lines to your `.bash_profile` (or `.profile`):

```bash
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init --path)"
```

and then add the following lines to your `.bashrc`:

```bash
eval "$(pyenv init -)"
eval "$(pyenv virtualenv-init -)"
```

If you want more information about setting up `pyenv` once installed, please run

```console
pyenv init
```

and

```console
pyenv virtualenv-init
```

for the current configuration instructions.

If you are using a shell other than `bash` you should follow the
instructions that the `pyenv-installer` script outputs.

You will need to reload your shell for these changes to take effect so
you can begin to use `pyenv`.

For a list of Python versions that are already installed and ready to
use with `pyenv`, use the command `pyenv versions`.  To see a list of
the Python versions available to be installed and used with `pyenv`
use the command `pyenv install --list`.  You can read more about
the [many things that `pyenv` can do](https://github.com/pyenv/pyenv/blob/master/COMMANDS.md).
See the [usage information](https://github.com/pyenv/pyenv-virtualenv#usage)
for the additional capabilities that pyenv-virtualenv adds to the `pyenv`
command.

#### Creating the Python virtual environment ####

Once `pyenv` and `pyenv-virtualenv` are installed on your system, you
can create and configure the Python virtual environment with these
commands:

```console
cd cool-accounts
pyenv virtualenv <python_version_to_use> cool-accounts
pyenv local cool-accounts
pip install --requirement requirements-dev.txt
```

#### Installing the pre-commit hook ####

Now setting up pre-commit is as simple as:

```console
pre-commit install
```

At this point the pre-commit checks will run against any files that
you attempt to commit.  If you want to run the checks against the
entire repo, just execute `pre-commit run --all-files`.

## Coding Standards ##

This section outlines the coding standards and best practices for contributing
to the COOL accounts infrastructure.

### Terraform Best Practices ###

- **Use Modules**: Leverage existing modules from the cisagov organization when
  available (e.g., `cisagov/provisionaccount-role-tf-module`)
- **Variable Validation**: Add validation blocks to variables where appropriate
- **Output Documentation**: Include descriptions for all outputs
- **Resource Dependencies**: Use explicit dependencies (`depends_on`) only when
  implicit dependencies are insufficient
- **Data Sources**: Prefer data sources over hardcoded values for dynamic
  resource references
- **Locals**: Use locals for computed values that are used multiple times

### Naming Conventions ###

Follow these naming conventions for consistency across the codebase:

- **Resources**: Use snake_case for resource names
  (e.g., `aws_iam_role.provisionaccount_role`)
- **Variables**: Use snake_case with descriptive names
  (e.g., `provisionaccount_role_name`)
- **Outputs**: Use snake_case matching the resource being output
  (e.g., `provisionaccount_role`)
- **Files**: Use snake_case for Terraform files (e.g., `provisionaccount.tf`)
- **IAM Roles**: Use PascalCase for IAM role names (e.g., `ProvisionAccount`)
- **IAM Policies**: Use PascalCase for IAM policy names
  (e.g., `AssumeAnyRoleAnywhere`)

### Tagging Requirements ###

All AWS resources that support tags should include the following:

```hcl
tags = var.tags
```

The `tags` variable should be defined in each account's `variables.tf`:

```hcl
variable "tags" {
  type        = map(string)
  description = "Tags to apply to all AWS resources created."
  default     = {}
}
```

Common tags to include in `tfvars` files:

- `Team`: The team responsible for the resources
- `Application`: The application or account name
- `Workspace`: The Terraform workspace name
- `Environment`: The environment (e.g., "Production", "Development")

### Module Usage Guidelines ###

When using external modules:

- Pin module versions using Git tags or commit SHAs
- Document module sources in comments when not obvious
- Prefer cisagov modules over third-party alternatives
- Review module code before adoption for security implications

Example:

```hcl
module "provisionaccount" {
  source = "github.com/cisagov/provisionaccount-role-tf-module"
  # Additional configuration...
}
```

### Code Organization ###

Each account directory should contain:

- `backend.tf`: Backend configuration for Terraform state
- `providers.tf`: AWS provider configuration
- `variables.tf`: Input variable definitions
- `outputs.tf`: Output definitions
- `versions.tf`: Terraform and provider version constraints
- `locals.tf`: Local value definitions (if needed)
- `README.md`: Account-specific documentation
- Additional `.tf` files for specific resources

## Pull Request Review Checklist ##

Use this checklist when reviewing pull requests:

### Code Quality ###

- [ ] Code follows the naming conventions documented above
- [ ] Variables have appropriate descriptions and types
- [ ] Outputs have descriptions
- [ ] No hardcoded values that should be variables
- [ ] Code is properly formatted (`terraform fmt`)
- [ ] No unused variables or outputs

### Security ###

- [ ] IAM policies follow least privilege principle
- [ ] No overly permissive resource policies (e.g., `*` resources)
- [ ] Sensitive variables are marked as `sensitive = true`
- [ ] No secrets or credentials in code
- [ ] Trust relationships are appropriately scoped
- [ ] S3 buckets block public access where appropriate

### Documentation ###

- [ ] README.md is updated if needed
- [ ] Variable descriptions are clear and complete
- [ ] Complex logic is commented
- [ ] Breaking changes are documented

### Testing ###

- [ ] `terraform validate` passes
- [ ] `terraform plan` shows expected changes
- [ ] Pre-commit hooks pass
- [ ] Changes have been tested in a non-production environment

### Compatibility ###

- [ ] Changes are backward compatible (or breaking changes are documented)
- [ ] Provider version constraints are appropriate
- [ ] Module version constraints are appropriate

## Testing Requirements ##

Before submitting a pull request, ensure your changes pass all validation:

### Local Validation ###

1. **Format Check**: Run `terraform fmt -check -recursive` to verify formatting
1. **Validation**: Run `terraform validate` in each modified directory
1. **Pre-commit Hooks**: Run `pre-commit run --all-files` to execute all linters

### Pre-commit Hooks ###

This repository uses pre-commit hooks to enforce code quality. The hooks
include:

- **Terraform**: `terraform_fmt`, `terraform_validate`
- **Python**: `black`, `flake8`, `isort`, `mypy`, `bandit`
- **Shell**: `shfmt`, `shellcheck`
- **Markdown**: `markdownlint`
- **YAML**: `yamllint`
- **General**: JSON validation, trailing whitespace, end-of-file fixes

To run all hooks manually:

```console
pre-commit run --all-files
```

### Terraform Init ###

Before running `terraform validate`, you must initialize Terraform in each
account directory:

```console
cd <account_directory>
terraform init -backend=false
```

The `-backend=false` flag allows initialization without backend credentials,
which is sufficient for validation purposes.

## Security Review Checklist ##

For changes that affect security-sensitive resources, use this additional
checklist:

### IAM Changes ###

- [ ] New roles follow the principle of least privilege
- [ ] Trust relationships are limited to necessary principals
- [ ] Policy conditions are used where appropriate (e.g., `aws:PrincipalOrgID`)
- [ ] No wildcard (`*`) actions unless absolutely necessary
- [ ] No inline policies (use managed policies instead)
- [ ] Role and policy names follow naming conventions

### Network Changes ###

- [ ] Security groups follow least-privilege principles
- [ ] No unrestricted inbound access (0.0.0.0/0) unless explicitly required
- [ ] VPC configurations are appropriate for the use case
- [ ] Network ACLs are correctly configured

### Data Protection ###

- [ ] S3 buckets have appropriate access policies
- [ ] S3 buckets block public access
- [ ] Encryption at rest is enabled for sensitive data
- [ ] KMS key policies follow least privilege
- [ ] Sensitive outputs are marked as sensitive

### Cross-Account Access ###

- [ ] Cross-account roles have appropriate trust policies
- [ ] External account access is documented and justified
- [ ] Organization ID conditions are used where appropriate

### Compliance ###

- [ ] Changes comply with organizational security policies
- [ ] Changes are documented appropriately
- [ ] Security team review is requested for significant changes

For more detailed security guidance, see [SECURITY.md](SECURITY.md).

## Public domain ##

This project is in the public domain within the United States, and
copyright and related rights in the work worldwide are waived through
the [CC0 1.0 Universal public domain
dedication](https://creativecommons.org/publicdomain/zero/1.0/).

All contributions to this project will be released under the CC0
dedication. By submitting a pull request, you are agreeing to comply
with this waiver of copyright interest.
