# Lesson 4A — Terraform

## Section 7.4 — Terraform build evidence

| Date (local) | Time zone | Region | VPC ID | CIDR | Terraform version | AWS provider version | `apply` result | Screenshots |
|--------------|-----------|--------|--------|------|-------------------|----------------------|----------------|-------------|
| 2026-12-10 | America/Chicago | eu-west-1 | vpc-080300283374dae95 | 10.32.0.0/16 | 1.17.3 | 3.76.1 | Apply complete! Resources: 1 added | `screenshots/tf_apply.jpg`, `screenshots/tf_vpc_console.jpg` |

## Section 8.6 — Class 5 lab evidence

| Date (local) | Time zone | Bucket name (account number blurred) | State key | VPC ID | NAT gateway ID | Resources added (8.4) | Resources destroyed (8.5) | Screenshots |
|--------------|-----------|--------------------------------------|-----------|--------|----------------|-----------------------|---------------------------|-------------|
| 2026-12-12 | America/Chicago | seir-tfstate-XXXXXXXXXXXX-jcook | class5/terraform.tfstate | vpc-080300283374dae95 | nat-04e2c102d2c8c3f9b | 17 | 18 | `tf_bootstrap.jpg`, `tf_migrate.jpg`, `tf_network_apply.jpg`, `tf_network_console.jpg`, `tf_destroy.jpg`, `tf_destroy_2.jpg` |

Notes:
- The destroy was run from a saved plan, so the output says "Apply complete! ... 18 destroyed" instead of "Destroy complete!".
- The destroy evidence didn't fit on one screen, so it is split across `tf_destroy.jpg` and `tf_destroy_2.jpg`.

## Section 10.5 — 21 deployments evidence

| Run | Date (local) | Terraform resource | `Name` tag | VPC CIDR | Plan file | Plan says | Destroyed? | Screenshot |
|-----|--------------|--------------------|------------|----------|-----------|-----------|------------|------------|
| 01 | 2026-12-14 | `aws_vpc.run01` | run01 | 10.182.0.0/16 | `tfplan-1797268128.txt` | 18 to add | Yes — 18 destroyed | `runs/run01/run01_resource_map.jpg` |
| 02 | 2026-12-14 | `aws_vpc.run02` | run02 | 10.183.0.0/16 | `tfplan-1797270282.txt` | 18 to add | Yes — 18 destroyed | `runs/run02/run02_resource_map.jpg` |
| 03 | 2026-12-14 | `aws_vpc.run03` | run03 | 10.184.0.0/16 | `tfplan-1797271927.txt` | 18 to add | Yes — 18 destroyed | `runs/run03/run03_resource_map.jpg` |
| 04 | 2026-12-14 | `aws_vpc.run04` | run04 | 10.185.0.0/16 | `tfplan-1797272664.txt` | 18 to add | Yes — 18 destroyed | `runs/run04/run04_resource_map.jpg` |
| 05 | 2026-12-14 | `aws_vpc.run05` | run05 | 10.186.0.0/16 | `tfplan-1797273566.txt` | 18 to add | Yes — 18 destroyed | `runs/run05/run05_resource_map.jpg` |
| 06 | 2026-12-14 | `aws_vpc.run06` | run06 | 10.187.0.0/16 | `tfplan-1797274532.txt` | 18 to add | Yes — 18 destroyed | `runs/run06/run06_resource_map.jpg` |
| 07 | 2026-12-14 | `aws_vpc.run07` | run07 | 10.188.0.0/16 | `tfplan-1797308637.txt` | 18 to add | Yes — 18 destroyed | `runs/run07/run07_resource_map.jpg` |
| 08 | 2026-12-15 | `aws_vpc.run08` | run08 | 10.189.0.0/16 | `tfplan-1797354515.txt` | 18 to add | Yes — 18 destroyed | `runs/run08/run08_resource_map.jpg` |
| 09 | 2026-12-15 | `aws_vpc.run09` | run09 | 10.190.0.0/16 | `tfplan-1797355218.txt` | 18 to add | Yes — 18 destroyed | `runs/run09/run09_resource_map.jpg` |
| 10 | 2026-12-15 | `aws_vpc.run10` | run10 | 10.191.0.0/16 | `tfplan-1797355992.txt` | 18 to add | Yes — 18 destroyed | `runs/run10/run10_resource_map.jpg` |
| 11 | 2026-12-15 | `aws_vpc.run11` | run11 | 10.192.0.0/16 | `tfplan-1797356504.txt` | 18 to add | Yes — 18 destroyed | `runs/run11/run11_resource_map.jpg` |
| 12 | 2026-12-15 | `aws_vpc.run12` | run12 | 10.193.0.0/16 | `tfplan-1797357059.txt` | 18 to add | Yes — 18 destroyed | `runs/run12/run12_resource_map.jpg` |
| 13 | 2026-12-15 | `aws_vpc.run13` | run13 | 10.194.0.0/16 | `tfplan-1797357655.txt` | 18 to add | Yes — 18 destroyed | `runs/run13/run13_resource_map.jpg` |
| 14 | 2026-12-15 | `aws_vpc.run14` | run14 | 10.195.0.0/16 | `tfplan-1797358619.txt` | 18 to add | Yes — 18 destroyed | `runs/run14/run14_resource_map.jpg` |
| 15 | 2026-12-16 | `aws_vpc.run15` | run15 | 10.196.0.0/16 | `tfplan-1797440631.txt` | 18 to add | Yes — 18 destroyed | `runs/run15/run15_resource_map.jpg` |
| 16 | 2026-12-16 | `aws_vpc.run16` | run16 | 10.197.0.0/16 | `tfplan-1797441150.txt` | 18 to add | Yes — 18 destroyed | `runs/run16/run16_resource_map.jpg` |
| 17 | 2026-12-16 | `aws_vpc.run17` | run17 | 10.198.0.0/16 | `tfplan-1797441585.txt` | 18 to add | Yes — 18 destroyed | `runs/run17/run17_resource_map.jpg` |
| 18 | 2026-12-16 | `aws_vpc.run18` | run18 | 10.199.0.0/16 | `tfplan-1797442061.txt` | 18 to add | Yes — 18 destroyed | `runs/run18/run18_resource_map.jpg` |
| 19 | 2026-12-16 | `aws_vpc.run19` | run19 | 10.200.0.0/16 | `tfplan-1797442560.txt` | 18 to add | Yes — 18 destroyed | `runs/run19/run19_resource_map.jpg` |
| 20 | 2026-12-16 | `aws_vpc.run20` | run20 | 10.201.0.0/16 | `tfplan-1797443013.txt` | 18 to add | Yes — 18 destroyed | `runs/run20/run20_resource_map.jpg` |
| 21 | 2026-12-16 | `aws_vpc.run21` | run21 | 10.202.0.0/16 | `tfplan-1797443473.txt` | 18 to add | Yes — 18 destroyed | `runs/run21/run21_resource_map.jpg` |

## Section 12 — Evidence table

| Item | File | Done? |
|------|------|-------|
| Maarek SAA — Section 12 (Amazon S3 Introduction) quiz completed | `screenshots/Maarek_Section12_quiz.jpg` | Yes |
| Maarek SAA — Section 13 (Advanced Amazon S3) quiz completed | `screenshots/Maarek_Section13_quiz.jpg` | Yes |
| Udemy — Terraform certification course, Sections 3–4 | `screenshots/Udemy_TFCert_Sections3-4.jpg` | Yes |
| Udemy — AWS Terraform course, Section 2 (videos 10–16) and Section 3 | `screenshots/Udemy_AWSTF_Sections2-3.jpg` | Yes |
| Week 7 — everything, including BAM_7.1–7.7 | `../lesson4_vpc/` (every file in Section 3) | No — BAM_7.3: still reviewing my classmate's CR |
| Terraform prerequisite check — every check passing | `screenshots/tf_prereq_check.jpg` | Yes |
| Terraform build — apply, state list, state show | `screenshots/tf_apply.jpg` | Yes |
| VPC `app1` in the console, `eu-west-1` | `screenshots/tf_vpc_console.jpg` | Yes |
| Terraform build evidence table (Section 7.4) | in this README | Yes |
| Notes: What Terraform did | `lesson4a_notes.md` | No |
| Class 5 lab — S3 bucket bootstrapped | `screenshots/tf_bootstrap.jpg` | Yes |
| Class 5 lab — state migrated to S3, exit code 0 | `screenshots/tf_migrate.jpg` | Yes |
| Class 5 lab — files 2–5 applied, 18 resources | `screenshots/tf_network_apply.jpg`, `screenshots/tf_network_console.jpg` | Yes |
| Class 5 lab — network destroyed with a reviewed plan | `screenshots/tf_destroy.jpg`, `screenshots/tf_destroy_2.jpg` | Yes |
| Class 5 lab evidence table (Section 8.6) | in this README | Yes |
| Notes: Remote state and the network | `lesson4a_notes.md` | Yes |
| 21 deployments — resource map + plan text for each run | `runs/run01/` … `runs/run21/` | Yes |
| 21 deployments evidence table (Section 10.5) | in this README | Yes |
| Notes: 21 runs | `lesson4a_notes.md` | No |
| Terraform interview quiz (12 questions, collaborative — names and sources on every answer) | `terraform_interview_JasonCook.txt` | No |
| **BAM_8.1** — my own VPC built, checked, and destroyed | `screenshots/BAM_8.1.jpg` | Yes |
| Notes: My own VPC (BAM_8.1) | `lesson4a_notes.md` | Yes |

- **Link to my Week 7 folder on GitHub:** https://github.com/jcook8230-dotcom/seir-foundations_wookiee/tree/main/seir-foundations_lumpy-homework/module1/lesson4_vpc
- **Week 7 and Week 8 items I finished this week:** TODO
- **My change control ticket key (BAM_9.4, extra credit):** Not done
- **Did the prerequisite script pass on the first try? If not, what did you fix?** TODO
- **My class VPC ID (`app1`) from Terraform:** vpc-080300283374dae95
- **Confirmation that the class network (and its NAT gateway) is destroyed, and my S3 state bucket is kept:** The network was destroyed on 2026-12-12 from a reviewed destroy plan (18 destroyed, `terraform state list` empty). A CLI check on 2026-12-16 showed 0 NAT gateways and 0 Elastic IPs in eu-west-1. The S3 state bucket seir-tfstate-XXXXXXXXXXXX-jcook is kept.
- **My practice VPC's CIDR (BAM_8.1), and confirmation that it's destroyed:** 10.182.0.0/16 (vpc-013c6d277aee16797) — destroyed; `aws ec2 describe-vpcs` for it came back empty.
