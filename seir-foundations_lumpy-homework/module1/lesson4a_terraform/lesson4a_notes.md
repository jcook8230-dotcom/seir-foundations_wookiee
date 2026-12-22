# Lesson 4A Notes — Terraform

## What Terraform did

_TODO (Section 7.5): at least 5 sentences, in my own words, on init, plan, `aws_vpc.app1`, where my state lives, and what went wrong and how I fixed it._

## Mistakes I made

- **My tfvars file had the wrong name.** The example file got saved as `bootstrap_state` instead of `terraform.tfvars`, so `terraform plan` stopped and asked me to type `student_id`. Terraform only auto-loads a file named exactly `terraform.tfvars` (or `*.auto.tfvars`). It ignores any other name without warning. Fix: `mv bootstrap_state terraform.tfvars`.
- **I almost applied with the wrong student ID.** My first bootstrap plan used `jsun`, the example from the variable description. S3 bucket names can't be renamed, so I changed it to `jcook` and re-ran the plan **before** applying.
- **`head-object` with the placeholder still in it.** I ran it with `YOUR_BUCKET_NAME` and got `404 Not Found`.
- **`head-object` without the `--bucket` flag.** I typed the bucket name right after `head-object` and got `ParamValidation: the following arguments are required: --bucket`.
- **A typo in the key.** I typed `class5/terraform.tfstat` (missing the **e**) and got `404 Not Found` again. Lesson: a 404 means nothing exists at that **exact** bucket + key, so check every character.
- **My notes didn't save.** I wrote my BAM_8.1 answers but they never reached the file. Lesson: check for the white dot on the VS Code tab, and press Ctrl+S.

## Commands I now know by heart

**IPAD**
- `terraform init` — downloads the AWS provider and sets up the folder (once per folder)
- `terraform plan -out="$PLAN.plan"` — shows what will change and saves that exact plan to a file
- `terraform apply "$PLAN.plan"` — builds exactly what the saved plan says
- `terraform destroy` — deletes everything in this folder's state

**Before planning**
- `terraform fmt` — fixes spacing and indentation in my .tf files
- `terraform validate` — checks the syntax and references before I plan

**Reading plans and state**
- `terraform show -no-color "$PLAN.plan" > "$PLAN.txt"` — turns the binary plan into a text file I can read and commit
- `terraform state list` — lists every resource Terraform is tracking (`| wc -l` counts them)
- `terraform state show aws_vpc.app1` — shows one resource's details (ID, CIDR, tags)

**Remote state**
- `terraform init -migrate-state` — moves my state file from my computer into the S3 bucket
- `aws s3api head-object --bucket <my-bucket> --key class5/terraform.tfstate` — proves the state file exists in the bucket
- `terraform plan -detailed-exitcode; echo "exit code: $?"` — exit code 0 means no changes, so the state matches AWS

**The 21 runs**
- `sed -i 's/run20/run21/g; s/10\.201\./10.202./g' *.tf` — renames the run and changes the CIDR in every .tf file at once (this was my last run)

## Remote state and the network

Bootstrap is a separate folder where the S3 bucket is created; the class5 folder only points to it, which makes it safe to run destroy in the class5 folder. The migrate-state command moved my state file from my local computer up to the S3 bucket seir-tfstate-XXXXXXXXXXXX-jcook, and the key was named class5/terraform.tfstate. I checked that the state file was there with `aws s3api head-object`. After `terraform init -migrate-state`, `terraform plan -detailed-exitcode` returned exit code 0, meaning no changes. A new VPC was not created, and Terraform found my existing VPC inside the S3 state file. The IGW lets outbound and inbound traffic to and from the internet, while the NAT only lets outbound traffic go to the internet, with no inbound traffic. The NAT sits in the public 1a subnet and uses the IGW for internet traffic. The private subnets point to the NAT and not the IGW because you wouldn't want the internet to be able to reach the private instances directly; in the real world that could cause a data breach. My only NAT is in 1a, so if 1a goes down, the private subnets in 1b and 1c would lose their connection to the internet, but they can still communicate inside the VPC. To fix this, I would create two additional NAT gateways in 1b and 1c. I destroyed the network because the NAT and the Elastic IP were billing by the hour. I kept the S3 bucket because that is where the state file is kept, and versioning keeps backup copies of it.

## BAM

### BAM_8.1 — My own Terraform VPC

- **VPC ID:** `vpc-013c6d277aee16797`
- **CIDR:** `10.182.0.0/16`

**Where Terraform shows that `Owner` came from `default_tags`:** In the `terraform state show` output, `tags` only shows `Name`, which I set in `1-VPC.tf`. `tags_all` also shows `Owner = Chewbacca` (and `Project`), because it adds the `default_tags` from the provider block in `0-Auth.tf`.

**Why a separate folder keeps the class VPC safe:** Each folder has its own state file. `terraform destroy` only deletes resources listed in the current folder's state file. Because `app1` is only in class5's state, running destroy in `bam8_mine` cannot affect the class VPC.
