# Lesson 4 Notes

## How I put each EC2 in a different public subnet

I built my VPC, Jason_Cook-vpc (10.182.0.0/16, vpc-010a6a19cac771d3c), in us-east-1
using the "VPC and more" wizard, which created my 3 public and 6 private subnets,
the Internet Gateway, and the route tables.

When launching each instance, I chose the VPC and subnet under **Network settings → Edit**.
I picked Jason_Cook-vpc every time, then a different public subnet for each one:
public1-us-east-1a (10.182.1.0/24) for A, public2-us-east-1b (10.182.2.0/24) for B,
and public3-us-east-1c (10.182.3.0/24) for C. I checked the CIDR shown in the subnet
dropdown each time so I knew the instance would land in the right place.

To get a public IPv4 address, I set **Auto-assign public IP** to **Enable** in the
same Network settings section.

Before the page would load on port 80, a few things had to be in place: the public
route table needed a 0.0.0.0/0 → Internet Gateway route, my security group (Jason_Cook)
had to be in my VPC and allow HTTP port 80 from anywhere (0.0.0.0/0), DNS hostnames had to be on
so the instance got a Public IPv4 DNS name, and the User Data script had to finish
running (about 1–2 minutes).

### What went wrong and how I fixed it

- In the wizard, two subnet CIDR boxes said "Must be a valid IPv4 CIDR" even though
  the text looked right. I fixed it by deleting a space that got copied over when I pasted the IP addresses.
- My first instance (i-0c4d802e89d73bcbb) landed in private6-us-east-1c with private IP
  10.182.23.68. That's Private Subnet 2, not a public subnet, so it didn't count.
  It happened because I selected the wrong subnet when I created the EC2 instance.
  I terminated it and relaunched in public3-us-east-1c.
- Edge hid "http://" in the address bar. I clicked inside the address bar so the full
  http:// address showed before taking each screenshot.
- I forgot to enable DNS hostnames a few times, so my instances had no Public IPv4 DNS name.
  I fixed it in VPC → Your VPCs → Actions → Edit VPC settings by turning on DNS hostnames.
- I forgot to add the security group to my last instance, so the page would not load on port 80.
  I fixed it by editing the instance's security groups to add Jason_Cook and restarting the instance.

### Cleanup

First, I terminated the EC2 instances, then I deleted the NAT gateway, and finally I deleted the VPC.
I gave each step enough time to finish before moving on to the next one, so I didn't get any error messages.

## BAM (extra credit)

All BAM terminal work was done in AWS CloudShell (us-east-1), so there is no EC2 Instance ID.

### BAM_7.1 — Check your math with Python

**By hand, before running the script:**
- public-a 10.182.1.0/24: 32 − 24 = 8 host bits → 2^8 = 256 total. Mask 255.255.255.0
  (24 ones = 255.255.255, last octet 00000000 = 0). AWS usable: 256 − 5 = 251.
- private1-a 10.182.11.0/24: same size, so mask 255.255.255.0 and 251 AWS usable.

**Did the script agree?** Yes. The script showed mask 255.255.255.0 and 251 AWS usable
for both, matching my hand math. Neither of us was wrong.

**Breaking it on purpose:** I changed public-b to 10.182.1.0/24 (the same as public-a).
The script printed:

    PLAN FAILED:
      - public-a 10.182.1.0/24 OVERLAPS public-b 10.182.1.0/24

Then I changed public-b back to 10.182.2.0/24 and it printed PLAN OK again.

### BAM_7.2 — Plan the build in Jira

**Space:** SEIR-Net_JasonCook (key SEIR)

| Key | Type | Summary | Story points |
|-----|------|---------|--------------|
| SEIR-1 | Epic | Build us-east-1 VPC (10.182.0.0/16) | — |
| SEIR-2 | Story | As the public tier, I need 3 public subnets in 3 AZs so that users can reach the bank's website over HTTP on port 80 | 3 |
| SEIR-3 | Story | As the application tier (Private1), I need 3 private subnets in 3 AZs so that the app keeps running on the other 2 AZs if one AZ goes down | 3 |
| SEIR-4 | Story | As the database tier (Private2), I need 3 private subnets in 3 AZs so that the database has no internet route and sensitive data stays private | 3 |
| SEIR-5 | Task | [Shared] VPC Jason_Cook-vpc — 10.182.0.0/16 | 1 |
| SEIR-6 | Task | [Shared] Internet Gateway Jason_Cook-igw | 1 |
| SEIR-7 | Task | [Public] Route table Jason_Cook-rtb-public | 2 |
| SEIR-8 | Task | [Private] Route table Jason_Cook-rtb-private | 2 |
| SEIR-9 | Task | [Public] Subnet public-a — 10.182.1.0/24 — us-east-1a | 1 |
| SEIR-10 | Task | [Public] Subnet public-b — 10.182.2.0/24 — us-east-1b | 1 |
| SEIR-11 | Task | [Public] Subnet public-c — 10.182.3.0/24 — us-east-1c | 1 |
| SEIR-12 | Task | [Private1] Subnet private1-a — 10.182.11.0/24 — us-east-1a | 1 |
| SEIR-13 | Task | [Private1] Subnet private1-b — 10.182.12.0/24 — us-east-1b | 1 |
| SEIR-14 | Task | [Private1] Subnet private1-c — 10.182.13.0/24 — us-east-1c | 1 |
| SEIR-15 | Task | [Private2] Subnet private2-a — 10.182.21.0/24 — us-east-1a | 1 |
| SEIR-16 | Task | [Private2] Subnet private2-b — 10.182.22.0/24 — us-east-1b | 1 |
| SEIR-17 | Task | [Private2] Subnet private2-c — 10.182.23.0/24 — us-east-1c | 1 |

Total: 24 story points (9 in stories, 15 in tasks).

### BAM_7.3 — Change request, reviewed by a classmate

**CR key:** SEIR-18 · **Reviewer:** Emonie Lewis (approved 2026-12-20)

Emonie asked: "Will you have a NAT gateway for all subnets?" I answered that a NAT gateway would only ever be used by private subnets, but this build does not have any NAT gateways or Elastic IP addresses, so the private subnets only have the local route. The private subnets don't need to reach the internet, and a NAT gateway charges by the hour, so leaving it out keeps the design simpler and free.

**CR I reviewed:** TODO — Emonie's CR not ready yet (as of 12/20).

### BAM_7.4 — Private tiers + Resource map

**VPC ID:** vpc-0b3e8f0b61c94ddcf (us-east-1, 10.182.0.0/16) — built 2026-12-20, then deleted

**What was wrong or missing in my plan:** The console pre-filled each subnet's CIDR with `10.182.0.0/20`, which wasn't in my plan, so I replaced it with my own /24s (`10.182.1.0/24` and the others) and checked that each one showed 256 IPs. The Resource map also showed 3 route tables instead of the 2 in my plan, because AWS made the main route table automatically with the VPC.

**How I deleted it:** I used **Delete VPC**, and the console showed a list of everything inside it (subnets, route tables, IGW) and deleted them all at once in a single step. AWS didn't refuse anything. This was quicker than the step-by-step rollback plan in my CR, but next time I would follow the CR's order so the rollback matches what was approved.

### BAM_7.6 — Plan as code: create your Jira backlog with Python

I created the space SEIR-NetCode_JasonCook (key SNJ) and ran `vpc_to_jira.py` from AWS CloudShell,
next to `check_my_vpc.py` and my `.env`. I ran `--dry-run` first (1 Epic + 14 Tasks, nothing created),
then `--verify` (Jira OK — space SNJ), then the real run once. It created epic SNJ-1 and tasks
SNJ-2 through SNJ-15, and saved the keys in `vpc-jira-import.json`.

**One subnet task the script created (SNJ-7, public-a):**

    Tier: public.
    CIDR: 10.182.1.0/24  Mask: 255.255.255.0
    Total addresses: 256  AWS usable: 251
    Usable range: 10.182.1.4 - 10.182.1.254
    Auto-assign public IPv4: ON.
    Pick the AZ from my network_architecture file. Done when the subnet exists with this CIDR and the right route table.

**Compared to my hand-typed task from BAM_7.2 (SEIR-9, public-a):** The script's numbers are
calculated from my plan in `check_my_vpc.py`, so there are no typing mistakes. My hand-typed
SEIR-9 has three things the script's task doesn't: the AZ (us-east-1a), the route table name
(Jason_Cook-rtb-public), and a story point estimate.

**Where would I add AZs?** In the `build_items()` function. It builds the epic and every task
description as plain dicts, before any Jira call, so that's where the AZ would go into each
subnet task.

**Why save `vpc-jira-import.json` after every ticket?** If Jira crashed right after SNJ-9, the
rest of the script wouldn't finish. Because the file is saved after every ticket, it shows exactly
how far the script got, which helps with troubleshooting. It also stops duplicates: the file
already exists, so the run-once guard refuses to run again. If it only saved at the end, there
would be no file, and a rerun would create SNJ-1 to SNJ-9 a second time.

### BAM_7.7 — Get ready for next week: runbook Steps 0–3

**My Step 0 row:** Windows + Git Bash. I use a Bash terminal on Windows (MSYS2 UCRT64,
which works the same way as Git Bash), not PowerShell, so it can run the .sh script.

**Results:** aws-cli/2.39.6 (version 2), `aws sts get-caller-identity` showed my lab account,
GNU bash 5.3.15 (newer than 4), and `bash -n create_balerica_vpc.sh` printed SYNTAX OK.
I stopped after Step 3 and did not run the script.

**Problems:** None. Everything ran fine in Saturday's class and again for this screenshot.
There were no CRLF line-ending problems, since `bash -n` passed on the first try. The only
message was a harmless "collided paths" warning when cloning, because Windows treats
README.md and readme.md as the same file name.
