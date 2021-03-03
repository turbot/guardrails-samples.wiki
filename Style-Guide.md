## General

### Inline Comments

- All inline comments should not exceed 120 character per line.

## Terraform

### Files
- All Turbot policies should be grouped together with filename `*_policies.tf`
- All Terraform scripts should have a functioning example with the filename `demo.tfvars`
- All Variables should be grouped together in a file `variables.tf`
- All Providers should be grouped together in a file `providers.tf`
- All variables should have a Terraform output item show the current value in file `outputs.tf`
- Smart folders can live in their own file called `smart_folders.tf`
- **NOTE** We need a standard for naming of files which contains cloud specific resources

### Turbot policies

When creating a Turbot policy item in Terraform, the item must contain the following comments
- Name of policy
- Hyperlink to policy documentation on Turbot.com

Example: 
```
# AWS > S3 > Bucket > Access Logging
# https://turbot.com/v5/mods/turbot/aws-s3/inspect#/policy/types/bucketAccessLogging
resource "turbot_policy_setting" "aws_s3_bucket_access_logging" {
  count    = var.enable_aws_s3_bucket_access_logging ? 1 : 0
  resource = turbot_smart_folder.aws_logging.id
  type     = "tmod:@turbot/aws-s3#/policy/types/bucketAccessLogging"
  value    = "Check: Enabled"
}
```