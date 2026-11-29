# aws-billing-store

Automates deployment of an AWS Cost and Usage Report 2.0 (CUR 2.0) export and a query-ready Amazon Athena analytics setup with zero Lambda functions, no EventBridge rules, and no Glue crawlers.

## Architecture

Two CloudFormation stacks deploy all resources: a regional store stack in your target AWS region and a Data Exports stack in `us-east-1` (where AWS Billing and Cost Management Data Exports manages exports).

```mermaid
flowchart LR
    BCM["AWS Data Exports (us-east-1)\nCUR 2.0 (PARQUET, OVERWRITE_REPORT)"] -->|"s3:PutObject"| S3["S3 ReportBucket (Target Region)\n{prefix}/{export}/data/BILLING_PERIOD=YYYY-MM/"]
    Athena["Athena WorkGroup (Engine v3)\nManaged Query Results"] -->|"Queries"| Glue["Glue Database & Table\nFixed CUR 2.0 Schema + Partition Projection"]
    Glue -->|"Reads Parquet"| S3
```

AWS Data Exports writes hourly CUR 2.0 Parquet files directly to the encrypted S3 bucket using `OVERWRITE_REPORT`. The Glue table defines the fixed CUR 2.0 schema and uses Athena Partition Projection on `billing_period` (`yyyy-MM`) so new monthly partitions are queryable immediately without maintaining Hive symlinks or running partition lambdas. Athena Engine v3 runs queries with Managed Query Results enabled, removing the need to provision and manage a separate query results S3 bucket.

## Deployed Resources

| Resource | Name / Template | Region |
| --- | --- | --- |
| Regional store stack | `aws-billing-<stage>-<branch>-billing-store` (`cfn/billing-store.yaml`) | Target region |
| Data export stack | `aws-billing-<stage>-<branch>-data-export-<region>` (`cfn/data-export.yaml`) | `us-east-1` |
| Glue database | `awsbilling_<branch>_<stage>` | Target region |
| Glue table | `cost_and_usage_report` | Target region |
| Athena workgroup | `aws-billing-<branch>-<stage>-workgroup` | Target region |

The regional stack provisions the retained S3 report bucket (AES-256 encryption, public access blocked, SSL-only bucket policy scoped to `bcm-data-exports.amazonaws.com` for the current account), the Glue database and table, and the Athena workgroup (default 1 GB scan cutoff per query).

## Prerequisites

1. An AWS account with permissions to deploy CloudFormation stacks and manage S3, Glue, Athena, and AWS Billing and Cost Management Data Exports.
2. [mise](https://mise.jdx.dev/) installed locally. Running `mise install` installs the pinned versions of `aws-cli`, `uv`, and `cfn-lint` defined in `mise.toml`.
3. Configured AWS credentials (for example via `AWS_PROFILE` or [direnv](https://direnv.net/)) and a target AWS region. Deployment tasks resolve the target region from `AWS_REGION`, `AWS_DEFAULT_REGION`, or the active AWS CLI profile (`aws configure get region`).

Install the pinned toolchain before linting or deploying:

```sh
mise install
```

## Usage

Lint the CloudFormation templates locally with `cfn-lint`:

```sh
mise run lint
```

Validate both templates against the AWS CloudFormation API:

```sh
mise run validate
```

Deploy both stacks in order (regional store stack first so the bucket and bucket policy exist before Data Exports validates S3 write access):

```sh
mise run deploy
```

You can also run each stack deployment individually:

```sh
mise run deploy-store
mise run deploy-export
```

Override defaults with optional environment variables when deploying non-default environments:

- `AWS_REGION` or `AWS_DEFAULT_REGION`: target AWS region (defaults to `aws configure get region` from your active AWS CLI profile)
- `STAGE`: deployment stage (default `dev`)
- `BRANCH`: branch identifier (default `master`)
- `REPORT_PREFIX`: S3 key prefix for report output (default `cur`)

Example:

```sh
STAGE=prod BRANCH=main REPORT_PREFIX=cur mise run deploy
```

After deployment, verify that the export shows a `HEALTHY` status in the AWS Billing and Cost Management Data Exports console. Initial report delivery can take up to 24 hours.

## Sample Athena Queries

Select the `aws-billing-<branch>-<stage>-workgroup` workgroup and the `awsbilling_<branch>_<stage>` database in the Athena console. Always include a `billing_period` filter so Partition Projection scans only the target month.

Monthly unblended cost by account, service, and region:

```sql
SELECT
  line_item_usage_account_name,
  line_item_product_code,
  product['region'] AS region,
  ROUND(SUM(line_item_unblended_cost), 2) AS unblended_cost
FROM cost_and_usage_report
WHERE billing_period = '2026-11'
GROUP BY 1, 2, 3
ORDER BY unblended_cost DESC
LIMIT 25;
```

Monthly cost grouped by the `environment` cost allocation tag and service:

```sql
SELECT
  COALESCE(NULLIF(resource_tags['user_environment'], ''), 'untagged') AS environment,
  line_item_product_code,
  ROUND(SUM(line_item_unblended_cost), 2) AS unblended_cost
FROM cost_and_usage_report
WHERE billing_period = '2026-11'
GROUP BY 1, 2
ORDER BY unblended_cost DESC;
```

## Cost Allocation Tags

[AWS Cost Allocation Tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html) attach AWS-generated and user-defined resource tags to billing line items. In CUR 2.0, all activated tags are nested inside the `resource_tags` `map<string,string>` column rather than added as separate top-level columns. When you activate a new cost allocation tag in the Billing console, it appears automatically in `resource_tags` on future exports without modifying the Glue table schema or re-running a crawler.

CUR 2.0 prefixes keys in `resource_tags` with `aws_` for AWS-generated tags and `user_` for user-defined tags (for example, `resource_tags['user_environment']` or `resource_tags['aws_created_by']`).

Recommended AWS-generated tags to activate:

- `aws:cloudformation:stack-name`
- `aws:createdBy`

Recommended user-defined tags to activate:

- `environment`
- `branch`
- `service`
- `application`
- `component`

The `mise.toml` deployment tasks apply `environment`, `branch`, and `service` tags to both CloudFormation stacks, and CloudFormation propagates those stack tags to supported resources.

## Operational Notes

Data Exports updates the current billing period in place using `OVERWRITE_REPORT`. In the rare event that an Athena query runs while AWS is replacing Parquet files for that billing period, Athena can return a transient `HIVE_FILESYSTEM_ERROR`. Re-running the query resolves the error.

Athena Managed Query Results stores query output for 24 hours and supports console downloads up to 200 MB. For larger exports or long-term retention, use an Athena `UNLOAD` statement to write query results to a target S3 location.

Partition Projection maps `billing_period` from `ProjectionStartMonth` (default `2026-01`) through `NOW`. Querying months outside that range returns no rows unless `ProjectionStartMonth` is lowered in `cfn/billing-store.yaml`.

## License

This project is released under Apache 2.0 license and is copyright [Mark Wolfe](https://www.wolfe.id.au).
