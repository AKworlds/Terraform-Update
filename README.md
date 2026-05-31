# Terraform — Production AWS CFD Environment

Infrastructure as Code implementation of a secure, ITAR/DFARS-compliant AWS environment for aerospace CFD simulations. Every AWS resource is defined in code and deployable with a single command.

---

## What This Proves

The original environment was built manually through the AWS Console. This Terraform version reproduces the entire infrastructure from code — making it repeatable, auditable, and version-controlled.

| Manual Console | Terraform |
|---|---|
| 50+ clicks through AWS | `terraform apply` |
| Hard to reproduce exactly | Identical every time |
| No version history | Every change tracked in Git |
| One environment at a time | Dev/staging/prod with one variable |

---

## Key Results

| Metric | Before | After |
|---|---|---|
| Simulation runtime | 48+ hours | 6–8 hours |
| Cost per simulation | $384 | ~$21 |
| Cost reduction | — | **94%** |
| Max data loss on failure | Full run | **30 minutes** |
| Compliance | None | Full ITAR/DFARS |

---

## Repository Structure

```
Terraform-Update/
├── README.md
└── terraform/
    ├── main.tf          # EC2, ENI, Elastic IP, Placement Group
    ├── vpc.tf           # VPC, Subnet, IGW, Route Tables, NACLs, Security Groups
    ├── kms.tf           # Customer Managed Key + ITAR/DFARS key policy
    ├── storage.tf       # Three EBS volumes + snapshot lifecycle policy
    ├── iam.tf           # IAM roles, policies, S3 checkpoint bucket
    ├── monitoring.tf    # CloudWatch, Alarms, SSM, Inspector, CloudTrail
    ├── variables.tf     # All configurable input variables
    ├── outputs.tf       # Post-deploy values (IPs, IDs, SSM command)
    ├── user_data.sh     # Bootstrap: FIPS mode, volumes, checkpoint cron
    └── example.tfvars   # Configuration template
```

---

## What Each File Builds

**`main.tf` — Compute**
- EC2 `hpc7a.48xlarge` — AMD EPYC 4th Gen, 192 vCPUs, 300Gbps EFA
- Latest Amazon Linux 2023 AMI pulled automatically via data source
- ENI with static private IP `10.0.1.100` for predictable automation
- Cluster placement group for low-latency HPC networking
- IMDSv2 enforced (security best practice)

**`vpc.tf` — Network**
- VPC `10.0.0.0/16` with DNS support
- Private subnet only — no public IP on launch
- Network ACL: SSH admin-only inbound, HTTPS + NTP outbound
- Security Group: stateful, mirrors ITAR/DFARS traffic restrictions

**`kms.tf` — Encryption**
- Customer Managed Key (CMK) with AES-256-GCM
- `ViaService` condition locks key to EC2 in this region only
- Annual automatic key rotation — meets DFARS 252.204-7012
- Every Encrypt/Decrypt call logged to CloudTrail

**`storage.tf` — Three-Volume Design**

| Volume | Size | Type | IOPS | Purpose |
|---|---|---|---|---|
| Root | 100 GB | gp3 | 3,000 | OS + applications |
| Scratch | 1,000 GB | io2 Block Express | 64,000 | Active simulation data |
| Checkpoint | 500 GB | gp3 | 3,000 | Recovery snapshots |

80% storage cost reduction by matching performance to actual workload needs.

**`iam.tf` — Access Control**
- Least-privilege IAM role — KMS decrypt, S3 writes, CloudWatch metrics only
- No wildcard `*` actions on sensitive resources
- S3 bucket: versioning enabled, KMS encrypted, public access blocked

**`monitoring.tf` — Five Services**

| Service | What It Does |
|---|---|
| CloudWatch Agent | Per-core CPU, memory, per-volume disk I/O |
| Systems Manager | Patch management + session access without SSH bastion |
| CloudWatch Alarms | CPU >95%, disk >85%, memory >90% → SNS email |
| AWS Inspector | Weekly vulnerability scans, CVE checks |
| CloudTrail | Full audit trail — all API calls + KMS key usage |

**`user_data.sh` — Bootstrap Script**

Runs automatically on first boot:
- Enables FIPS 140-2 mode (`fips-mode-setup --enable`)
- Formats and mounts scratch and checkpoint volumes (XFS)
- Starts CloudWatch Agent and SSM Agent
- Configures checkpoint cron job every 30 minutes → encrypted S3 sync
- HPC network tuning for EFA performance
- Enables auditd for ITAR/DFARS user activity logging

---

## Compliance Mapping

| Requirement | Implementation |
|---|---|
| ITAR data protection | AES-256 encryption at rest on all volumes |
| DFARS 252.204-7012 | FIPS 140-2 validated modules via Amazon Linux 2023 |
| Audit trail | CloudTrail logging all API + KMS calls |
| Key rotation | Annual automatic rotation via KMS |
| Session logging | SSM Session Manager → encrypted S3 bucket |

---

## Deploy

```bash
git clone https://github.com/AKworlds/Terraform-Update
cd Terraform-Update/terraform

# Copy and edit the config template
cp example.tfvars terraform.tfvars
# Set your admin_cidr, alarm_email, and region

terraform init
terraform plan  -var-file="terraform.tfvars"
terraform apply -var-file="terraform.tfvars"
```

After apply, Terraform outputs:

```
instance_id         = "i-0abc123..."
private_ip          = "10.0.1.100"
elastic_ip          = "54.x.x.x"
kms_key_alias       = "alias/cfd-aerospace-cmk"
ssm_connect_command = "aws ssm start-session --target i-0abc123..."
cost_summary        = "~$21 per simulation vs $384 on m5.24xlarge"
```

> **Note:** `hpc7a` instances are only available in specific regions and AZs.
> For testing without cost, set `instance_type = "t3.micro"` in your tfvars.

---

## Connect to Instance

No SSH bastion needed — uses AWS Systems Manager:

```bash
aws ssm start-session --target <instance-id> --region us-east-1
```

---

## Destroy

```bash
terraform destroy -var-file="terraform.tfvars"
```

Always destroy test environments to avoid AWS charges.

---

## Technologies

- **Terraform** >= 1.0
- **AWS:** EC2, EBS, VPC, KMS, IAM, S3, CloudWatch, Systems Manager, Inspector, CloudTrail, SNS, DLM
- **Amazon Linux 2023** (FIPS 140-2 validated)
- **Languages:** HCL 88% · Shell 12%

---

## Connect

- **Portfolio:** [amadukamara.com](https://amadukamara.com)
- **LinkedIn:** [linkedin.com/in/akmara](https://www.linkedin.com/in/akmara)
