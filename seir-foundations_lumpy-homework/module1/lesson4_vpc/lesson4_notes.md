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
