# DARTS shared infrastructure

Terraform configuration for the shared Azure infrastructure supporting DARTS modernisation and data migration.

## Contents

- Storage, Key Vault, Redis and networking.
- Migration databases, Data Factory, Logic Apps, virtual machines and backups.
- Application Insights, Log Analytics and alerts.
- B2C login and MFA assets in [b2c/](b2c/).
- Local migration container definitions in [docker-compose.yml](docker-compose.yml) and [dockerfile](dockerfile).

## Configuration

Environment settings are defined in `test.tfvars`, `stg.tfvars`, `demo.tfvars`, `ithc.tfvars` and `prod.tfvars`. Resources vary by environment.

Use the Terraform version in [.terraform-version](.terraform-version). Input definitions are in [variables.tf](variables.tf), with shared naming and environment conditions in [locals.tf](locals.tf).

Deployment uses the HMCTS infrastructure pipeline through [Jenkinsfile_CNP](Jenkinsfile_CNP) and [Jenkinsfile_parameterized](Jenkinsfile_parameterized).

## Shared upload limits

The following Key Vault settings are managed in [key-vaults.tf](key-vaults.tf), with defaults in [variables.tf](variables.tf).

| Vault key | Terraform input | Purpose | Consumed by | Default |
| --- | --- | --- | --- | --- |
| `MaxFileUploadSizeInMegabytes` | `max-file-upload-megabytes` | Maximum size of an individual file. | Modernised Gateway / DARTS API | 350 MB |
| `MaxFileUploadRequestSizeInMegabytes` | `max-file-upload-request-megabytes` | Maximum size of the entire upload request. | DARTS API | 360 MB |

To change a limit for one environment, set the corresponding Terraform input in that environment’s `.tfvars` file.
