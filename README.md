Terraform — Production AWS CFD Environment
Infrastructure as Code implementation of the Production-Ready AWS Cloud Operations Environment
This repo contains the full Terraform implementation of a secure, ITAR/DFARS-compliant AWS environment built for aerospace CFD simulations. Every AWS resource is defined in code and deployable with a single command.

What This Proves
The original environment was built manually through the AWS Console. This Terraform version reproduces the entire infrastructure from code — making it repeatable, auditable, and version-controlled.
Manual ConsoleTerraform50+ clicks through AWSterraform applyHard to reproduce exactlyIdentical every timeNo version historyEvery change tracked in GitOne environment at a timeDev/staging/prod with one variable

Infrastructure Built
┌─────────────────────────────────────────────────────────────┐
│                        AWS Cloud                            │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                VPC: 10.0.0.0/16                     │   │
│  │  ┌───────────────────────────────────────────────┐  │   │
│  │  │         Private Subnet: 10.0.1.0/24           │  │   │
│  │  │                                               │  │   │
│  │  │   ┌─────────────────────────────────────┐    │  │   │
│  │  │   │     EC2 hpc7a.48xlarge              │    │  │   │
│  │  │   │     Static IP: 10.0.1.100           │    │  │   │
│  │  │   │  ┌────────┬──────────┬──────────┐   │    │  │   │
│  │  │   │  │  Root  │ Scratch  │Checkpoint│   │    │  │   │
│  │  │   │  │ 100GB  │ 1000GB   │  500GB   │   │    │  │   │
│  │  │   │  │  gp3   │ io2 BX   │   gp3    │   │    │  │   │
│  │  │   │  └────────┴──────────┴──────────┘   │    │  │   │
│  │  │   │    All volumes AES-256 (KMS CMK)     │    │  │   │
│  │  │   └─────────────────────────────────────┘    │  │   │
│  │  └───────────────────────────────────────────────┘  │   │
│  │   CloudWatch │ KMS │ Systems Manager │ CloudTrail   │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘

Repository Structure
Terraform-Update/
├── README.md
└── terraform/
    ├── main.tf          # Provider, EC2, ENI, Elastic IP, Placement Group
    ├── vpc.tf           # VPC, Subnet, IGW, Route Tables, NACLs, Security Groups
    ├── kms.tf           # Customer Managed Key (CMK) + ITAR/DFARS key policy
    ├── storage.tf       # Three EBS volumes + snapshot lifecycle policy
    ├── iam.tf           # IAM roles, policies, S3 checkpoint bucket
    ├── monitoring.tf    # CloudWatch, Alarms, SSM, Inspector, CloudTrail
    ├── variables.tf     # All configurable input variables
    ├── outputs.tf       # Post-deploy values (IPs, IDs, SSM command)
    ├── user_data.sh     # Bootstrap: FIPS mode, volumes, checkpoint cron
    └── example.tfvars   # Configuration template

Key Results
MetricBeforeAfterSimulation runtime48+ hours6–8 hoursCost per simulation$384~$21Cost reduction—94%Max data loss on failureFull run30 minutesComplianceNoneFull ITAR/DFARS

What Each File Builds
main.tf — Compute Layer

EC2 hpc7a.48xlarge — AMD EPYC 4th Gen, 192 vCPUs, 300Gbps EFA
Latest Amazon Linux 2023 AMI pulled automatically via data source
ENI with static private IP 10.0.1.100 for predictable automation
Elastic IP for external access
Cluster placement group for low-latency HPC networking
IMDSv2 enforced (security best practice)

vpc.tf — Network Layer

VPC 10.0.0.0/16 with DNS support
Private subnet only — no public IP on launch
Network ACL: SSH admin-only inbound, HTTPS + NTP outbound
Security Group: stateful, mirrors ITAR/DFARS traffic restrictions

kms.tf — Encryption Layer

Customer Managed Key (CMK) with AES-256-GCM
ViaService condition locks key usage to EC2 in this region only
Annual automatic key rotation — meets DFARS 252.204-7012
Every Encrypt/Decrypt call logged to CloudTrail

storage.tf — Three-Volume Design
VolumeSizeTypeIOPSPurposeRoot100 GBgp33,000OS + applicationsScratch1,000 GBio2 Block Express64,000Active simulation dataCheckpoint500 GBgp33,000Recovery snapshots
80% storage cost reduction by matching performance to actual workload needs.
iam.tf — Access Control

Least-privilege IAM role — scoped to KMS decrypt, S3 writes, CloudWatch metrics only
No wildcard * actions on sensitive resources
S3 bucket: versioning enabled, KMS encrypted, public access fully blocked

monitoring.tf — Five Services
ServiceWhat It DoesCloudWatch AgentPer-core CPU, memory, per-volume disk I/OSystems ManagerPatch management + session access without SSH bastionCloudWatch AlarmsCPU >95%, disk >85%, memory >90% → SNS emailAWS InspectorWeekly vulnerability scans, CVE checksCloudTrailFull audit trail — all API calls + KMS key usage
user_data.sh — Bootstrap Script
Runs on first boot and configures:

FIPS 140-2 mode (fips-mode-setup --enable)
XFS format and mount for scratch and checkpoint volumes
CloudWatch Agent and SSM Agent startup
Checkpoint cron job every 30 minutes → encrypted S3 sync
HPC network tuning for EFA performance
Auditd for ITAR/DFARS user activity logging


Compliance Mapping
RequirementImplementationITAR data protectionAES-256 encryption at rest on all volumesDFARS 252.204-7012FIPS 140-2 validated modules via Amazon Linux 2023Audit trailCloudTrail logging all API + KMS callsKey rotationAnnual automatic rotation via KMSSession loggingSSM Session Manager → encrypted S3 bucket

Deploy
bashgit clone https://github.com/AKworlds/Terraform-Update
cd Terraform-Update/terraform

# Set your values
cp example.tfvars terraform.tfvars
# Edit: set your admin_cidr, alarm_email, and region

terraform init
terraform plan  -var-file="terraform.tfvars"
terraform apply -var-file="terraform.tfvars"
After apply, Terraform outputs:
instance_id          = "i-0abc123..."
private_ip           = "10.0.1.100"
elastic_ip           = "54.x.x.x"
kms_key_alias        = "alias/cfd-aerospace-cmk"
ssm_connect_command  = "aws ssm start-session --target i-0abc123..."
cost_summary         = "~$21 per simulation vs $384 on m5.24xlarge"

Note: hpc7a instances are available in specific regions and AZs only.
For testing without cost, set instance_type = "t3.micro" in your tfvars.


Connect to Instance (No SSH Bastion Needed)
bashaws ssm start-session --target <instance-id> --region us-east-1

Destroy
bashterraform destroy -var-file="terraform.tfvars"
Always destroy test environments to avoid AWS charges.

Technologies

Terraform >= 1.0
AWS: EC2, EBS, VPC, KMS, IAM, S3, CloudWatch, Systems Manager, Inspector, CloudTrail, SNS, DLM
Amazon Linux 2023 (FIPS 140-2 validated)
HCL 88% · Shell 12%
