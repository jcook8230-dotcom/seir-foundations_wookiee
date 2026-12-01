# Lesson 4 — VPC: Draw the Map Before You Build the City

## EC2 instance table (Section 5.4)

| Instance | Date (local) | Time zone | AZ | Public subnet (from my design) | Private IPv4 | VPC ID | Instance ID | Public IPv4 DNS | Screenshot | Terminated? |
|----------|--------------|-----------|----|--------------------------------|--------------|--------|-------------|-----------------|------------|-------------|
| A | 2026-11-30 | America/Chicago | us-east-1a | 10.182.1.0/24 | 10.182.1.48 | vpc-010a6a19cac771d3c | i-02efb0560276c314f | ec2-44-211-188-34.compute-1.amazonaws.com | `screenshots/public_subnet_a.jpg` | Yes |
| B | 2026-11-30 | America/Chicago | us-east-1b | 10.182.2.0/24 | 10.182.2.77 | vpc-010a6a19cac771d3c | i-0bab83ec820735f97 | ec2-3-84-10-16.compute-1.amazonaws.com | `screenshots/public_subnet_b.jpg` | Yes |
| C | 2026-11-30 | America/Chicago | us-east-1c | 10.182.3.0/24 | 10.182.3.145 | vpc-010a6a19cac771d3c | i-08520fbfad80de02b | ec2-54-226-171-252.compute-1.amazonaws.com | `screenshots/public_subnet_c.jpg` | Yes |

## Evidence checklist (Section 8)

| Item | File | Done? |
|------|------|-------|
| Bahga section 2.6 | — | Yes |
| `RFC_1918_Explanation.md` | — | Yes |
| Maarek SAA Section 27 | `screenshots/Maarek_Section27_quiz.jpg` | Yes |
| Subnet Mask - Explained video | — | Yes |
| Professor Messer Network+ 1.6 and 1.7 | — | Yes |
| Network architecture | `network_architecture_JasonCook.txt` | Yes |
| Class EC2 lab in my VPC: port 80, one per public subnet | `screenshots/public_subnet_a.jpg`, `public_subnet_b.jpg`, `public_subnet_c.jpg` | Yes |
| EC2 instance table (Section 5.4) | in this README | Yes |
| Notes: how I put each EC2 in a different subnet | `lesson4_notes.md` | Yes |
| Cisco Binary Game | `screenshots/binary_game_high_score.jpg` | Yes |
| Subnetting practice (20 questions) | `subnetting_practice_JasonCook.txt` | Yes |

- **My binary game high score:** 10,550 (level 4)
- **Subnetting practice: how many I got right on the first try (out of 20), and the one that took me longest:** 14 out of 20. The one that took me longest was Question 18, because it took time to figure out the network layout that best fit the question as asked.
- **My VPC CIDR and region:** `10.182.0.0/16` in `us-east-1`
- **The hardest part of the design, in 2–3 sentences:** The hardest part was remembering all the necessary steps in the right order. When I copied and pasted the subnet addresses, I pasted in extra spaces, which caused an error message I had to troubleshoot, and then my first instance landed in private6, so I had to start over. I also forgot to enable DNS hostnames a few times, and I forgot to add the security group to my last instance, so I had to edit its security groups and restart it.
