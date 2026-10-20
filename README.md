# AWS VPC Peering: Private Connectivity Between Two VPCs

A hands-on AWS networking project: two VPCs connected with **VPC peering**, two private servers that talk to each other over private IPs only, and one public **bastion host** for administration. Every route and security rule is explained, tested and cleaned up.

> Student project for **EWB Courses / AWS Architect Associate (Project 01)**.
> Built and tested by **Arslan Nagori** (AWS Internship Batch 1) in AWS Region `ap-south-1` (Mumbai) on 19 October 2026.

**Full report (PDF):** [docs/ArslanNagori_EWB_VPC_Peering.pdf](docs/ArslanNagori_EWB_VPC_Peering.pdf)

---

## Contents

- [What this project demonstrates](#what-this-project-demonstrates)
- [Architecture](#architecture)
- [Environment](#environment)
- [Address plan and resource inventory](#address-plan-and-resource-inventory)
- [How it was built](#how-it-was-built)
- [Security group rules](#security-group-rules)
- [Route tables](#route-tables)
- [Verification](#verification)
- [Controlled failure](#controlled-failure)
- [Forward path and return path](#forward-path-and-return-path)
- [Cleanup](#cleanup)
- [What I learned](#what-i-learned)
- [Repository structure](#repository-structure)
- [Privacy notes](#privacy-notes)
- [Author](#author)

---

## What this project demonstrates

- Planning **non-overlapping VPC and subnet CIDRs**.
- Creating public and private subnets with **explicit route table associations**.
- Activating a **peering connection**, adding **forward and return routes**, and allowing **only the required inbound traffic**.
- Proving the result with a **failed test before peering**, **successful tests after peering** and a **controlled failure** with recovery.
- Administering private servers through a bastion host with **SSH ProxyJump**, without ever copying the private key to a server.

## Architecture

<p align="center">
  <img src="docs/architecture.png" alt="Architecture: VPC A and VPC B connected by a peering connection, with a bastion host in the public subnet of VPC A" width="820">
</p>

- **Administration path:** laptop, then bastion, then App-A or App-B, using SSH ProxyJump.
- **Project traffic:** App-A and App-B talk over their private IPs through the peering connection.
- Peering does **not** give VPC B internet access through VPC A. VPC B has no internet gateway.

## Environment

| Item | Value |
|---|---|
| Region / Availability Zone | `ap-south-1` (Mumbai) / `ap-south-1a` |
| Operating system | Amazon Linux 2023 |
| Instances | 3 EC2 instances: bastion, App-A, App-B |
| Key pair | `ewb-lab` (RSA). The private key stays on my laptop and is never uploaded anywhere |
| Resource tags | `Project = EWB-VPC-Peering`, `Student = Arslan Nagori` |
| Local tools | Windows PowerShell with the OpenSSH client |

## Address plan and resource inventory

All resources were deleted after the lab (see [Cleanup](#cleanup)), so these IDs no longer exist in the account.

| Name tag | Resource ID | CIDR / private IP |
|---|---|---|
| `ewb-vpc-a` | `vpc-066c61815ec311910` | `10.10.0.0/16` |
| `ewb-vpc-b` | `vpc-09111bcea2f998c44` | `10.20.0.0/16` |
| `ewb-a-public` | `subnet-0903d62ba4b77190c` | `10.10.1.0/24` |
| `ewb-a-private` | `subnet-05250197d1cafbe17` | `10.10.2.0/24` |
| `ewb-b-private` | `subnet-0bd9a220a0ba1b137` | `10.20.1.0/24` |
| `ewb-igw-a` | `igw-043a3003687c300ac` | attached to VPC A |
| `ewb-rt-a-public` | `rtb-0ed044023975fe79b` | associated to `ewb-a-public` |
| `ewb-rt-a-private` | `rtb-042602270ee245c35` | associated to `ewb-a-private` |
| `ewb-rt-b-private` | `rtb-08db469820f2397b0` | associated to `ewb-b-private` |
| `ewb-sg-bastion` | `sg-0453c02b53c5d00bc` | VPC A |
| `ewb-sg-app-a` | `sg-0111ca44e8e4a33fc` | VPC A |
| `ewb-sg-app-b` | `sg-065cc25538c9528e4` | VPC B |
| `ewb-a-b-peer` | `pcx-0397e865dd3c22c3a` | VPC A (requester) to VPC B (accepter) |
| `ewb-bastion` | `i-0a62c8ff3d6c7a045` | `10.10.1.10` + public IPv4 `13.201.25.39` |
| `ewb-app-a` | `i-08feac567e754b385` | `10.10.2.10`, no public IP |
| `ewb-app-b` | `i-06d78e9352f042631` | `10.20.1.10`, no public IP |

**Why these CIDRs?** `10.10.0.0/16` and `10.20.0.0/16` do not overlap, and each `/24` subnet sits inside its own VPC range. Peering cannot be created between VPCs with overlapping CIDRs.

## How it was built

1. **VPC A** (`10.10.0.0/16`): two subnets (public and private), an internet gateway, a public route table with `0.0.0.0/0` to the internet gateway, and a private route table with only the local route.
   Screenshots: [`screenshots/01-network-build`](screenshots/01-network-build)
2. **VPC B** (`10.20.0.0/16`): one private subnet and a private route table with only the local route. No internet gateway.
3. **Security groups** scoped to individual lab hosts (see the [rules](#security-group-rules)).
   Screenshots: [`screenshots/02-security-and-instances`](screenshots/02-security-and-instances)
4. **Three EC2 instances** with fixed private IPs. Only the bastion gets a public IPv4 address.
5. **SSH config** with ProxyJump through the bastion: [`config/ssh-config.example`](config/ssh-config.example).
   Screenshots: [`screenshots/03-ssh-access`](screenshots/03-ssh-access)
6. **Peering connection** `ewb-a-b-peer`: requested from VPC A, accepted in VPC B, status Active.
7. **Routes on both sides** so requests and replies can both cross the peering connection.
   Screenshots: [`screenshots/04-peering-and-routes`](screenshots/04-peering-and-routes)

<p align="center">
  <img src="screenshots/04-peering-and-routes/cp03_peering_active.png" alt="Peering connection ewb-a-b-peer with status Active" width="820">
</p>

## Security group rules

| Security group | Type / port | Source | Why |
|---|---|---|---|
| `ewb-sg-bastion` (VPC A) | SSH / TCP 22 | My current public IPv4 `/32` | Only my laptop can reach the bastion |
| `ewb-sg-app-a` (VPC A) | SSH / TCP 22 | `10.10.1.10/32` (bastion) | Administration through the bastion |
| `ewb-sg-app-a` (VPC A) | ICMP Echo Request | `10.20.1.10/32` (App-B) | Lets App-B ping App-A |
| `ewb-sg-app-b` (VPC B) | SSH / TCP 22 | `10.10.1.10/32` (bastion) | ProxyJump arrives from the bastion private IP |
| `ewb-sg-app-b` (VPC B) | ICMP Echo Request | `10.10.2.10/32` (App-A) | Lets App-A ping App-B |

Outbound rules and network ACLs were left at their defaults (allow all). Security groups are stateful, so replies to permitted traffic are allowed automatically. SSH and ICMP are never opened to `0.0.0.0/0`.

Evidence: [`sg_bastion_inbound.png`](screenshots/02-security-and-instances/sg_bastion_inbound.png), [`sg_app_a_inbound.png`](screenshots/02-security-and-instances/sg_app_a_inbound.png) and [`fail_rule_restored.png`](screenshots/06-controlled-failure/fail_rule_restored.png) (App-B inbound rules).

## Route tables

| Route table | Destination | Target | Purpose |
|---|---|---|---|
| `ewb-rt-a-private` | `10.10.0.0/16` | local | Existing VPC A route |
| | `10.20.0.0/16` | `pcx-0397e865dd3c22c3a` | App-A to VPC B |
| `ewb-rt-b-private` | `10.20.0.0/16` | local | Existing VPC B route |
| | `10.10.0.0/16` | `pcx-0397e865dd3c22c3a` | Return path to VPC A |
| `ewb-rt-a-public` | `10.10.0.0/16` | local | Bastion to App-A |
| | `0.0.0.0/0` | `igw-043a3003687c300ac` | Bastion internet access |
| | `10.20.0.0/16` | `pcx-0397e865dd3c22c3a` | Bastion SSH to App-B |

**Why does the public subnet need a peering route?** ProxyJump makes the bastion open its own connection to App-B, so the bastion subnet must know how to reach VPC B. The more specific `10.20.0.0/16` route is chosen over the `0.0.0.0/0` internet route.

## Verification

| Test | Where / command | Result | Status |
|---|---|---|---|
| 01 Baseline | App-A, before peering: `ping -c 4 10.20.1.10` | 4 sent, 0 received, 100% packet loss | Expected failure |
| 02 Forward path | App-A, after routes: `ping -c 4 10.20.1.10` | 4 replies, 0% packet loss | Pass |
| 03 Reverse path | App-B, after routes: `ping -c 4 10.10.2.10` | 4 replies, 0% packet loss | Pass |
| 04 Private SSH | Laptop: `ssh ewb-app-b` | Shell on App-B through the bastion | Pass |
| 05 Isolation | EC2 instance details of App-A and App-B | No public IPv4 on either host | Pass |

**Test 01: baseline before peering (expected failure)**

<img src="screenshots/05-validation/test01_baseline_ping_fail.png" alt="App-A ping to App-B before peering: 100 percent packet loss" width="620">

**Test 02: forward path, App-A to App-B**

<img src="screenshots/05-validation/test02_forward_ping.png" alt="App-A ping to App-B after peering: 0 percent packet loss" width="620">

**Test 03: reverse path, App-B to App-A**

<img src="screenshots/05-validation/test03_reverse_ping.png" alt="App-B ping to App-A: 0 percent packet loss" width="620">

**Test 04: private SSH to App-B through the bastion.** The login line shows the source as the bastion private IP `10.10.1.10`.

<img src="screenshots/05-validation/test04_ssh_app_b.png" alt="SSH session on App-B through the bastion" width="620">

**Test 05: isolation, no public IPv4 on the private hosts**

<img src="screenshots/05-validation/test05_app_a_no_public_ip.png" alt="App-A instance details with no public IPv4 address" width="820">

<img src="screenshots/05-validation/test05_app_b_no_public_ip.png" alt="App-B instance details with no public IPv4 address" width="820">

## Controlled failure

To show that the security group is a separate control from routing, I removed **only** the ICMP Echo Request rule from `ewb-sg-app-b`, repeated the ping, then restored the exact rule. The SSH rule stayed in place the whole time.

1. **Rule removed:** only the SSH rule remains.

   <img src="screenshots/06-controlled-failure/fail_rule_removed.png" alt="ewb-sg-app-b with only the SSH rule" width="820">

2. **Ping stops:** 100% packet loss, although routes and peering are still correct.

   <img src="screenshots/06-controlled-failure/fail_ping_stops.png" alt="Ping from App-A to App-B with 100 percent packet loss" width="620">

3. **Rule restored:** SSH and ICMP Echo Request are both present again.

   <img src="screenshots/06-controlled-failure/fail_rule_restored.png" alt="ewb-sg-app-b with SSH and ICMP rules restored" width="820">

4. **Ping resumes:** 0% packet loss.

   <img src="screenshots/06-controlled-failure/fail_ping_resumes.png" alt="Ping from App-A to App-B with 0 percent packet loss" width="620">

**Conclusion:** an Active peering connection does not guarantee reachability. Routes and security rules both have to allow the traffic.

## Forward path and return path

**Forward path (App-A to App-B)**

1. App-A (`10.10.2.10`) sends an ICMP Echo Request to `10.20.1.10`.
2. `ewb-rt-a-private` matches `10.20.0.0/16` and sends the packet to the peering connection.
3. The packet arrives in VPC B and is delivered locally to App-B.
4. `ewb-sg-app-b` accepts it because ICMP Echo Request is allowed from `10.10.2.10/32`.

**Return path (App-B to App-A)**

1. App-B (`10.20.1.10`) answers with an Echo Reply addressed to `10.10.2.10`.
2. `ewb-rt-b-private` matches `10.10.0.0/16` and sends the reply to the same peering connection.
3. The reply reaches App-A. No extra security group rule is needed because security groups are stateful.

**Why a one-way route is not enough:** a request reaches VPC B only if VPC A has a route to it, but the reply comes back only if VPC B has a route to `10.10.0.0/16`.

**Why App-B's SSH source is the bastion private IP:** with ProxyJump, the bastion opens a new SSH connection to App-B, so App-B sees `10.10.1.10`, not my laptop.

## Cleanup

All lab resources were removed after the evidence was saved.

1. Terminated the three instances and confirmed no volumes remained.
2. Deleted the peering connection `ewb-a-b-peer`.
3. Deleted VPC A and VPC B together with their dependent resources (the console lists them before confirming).
4. Deleted the key pair `ewb-lab` and the local `.pem` file.
5. Ran a final search by tag `Project = EWB-VPC-Peering` in `ap-south-1`: **No resources.**

<img src="screenshots/07-cleanup/cleanup_6_final_tag_check.png" alt="Tag Editor search for Project EWB-VPC-Peering returns no resources" width="820">

More cleanup evidence: [`screenshots/07-cleanup`](screenshots/07-cleanup).

## What I learned

- **Peering is only the link.** Traffic flows only when both route tables point at the peering connection and the destination security group allows it.
- **Routes must exist in both directions.** The return route in `ewb-rt-b-private` matters as much as the forward route.
- **The SSH source is the bastion private IP.** With ProxyJump, App-B receives a new connection from `10.10.1.10`.
- **Active does not mean reachable.** The controlled failure showed a security group can block traffic while routes and peering stay healthy.
- **Peering is non-transitive.** VPC B cannot borrow VPC A's internet gateway, so the private hosts stay private.
- **Test before and after.** The saved baseline failure made the later success meaningful, and tagging every resource made the cleanup easy to verify.

## Repository structure

```text
aws-vpc-peering-project/
├── README.md
├── .gitignore
├── config/
│   └── ssh-config.example
├── docs/
│   ├── ArslanNagori_EWB_VPC_Peering.pdf
│   └── architecture.png
└── screenshots/
    ├── 01-network-build/
    ├── 02-security-and-instances/
    ├── 03-ssh-access/
    ├── 04-peering-and-routes/
    ├── 05-validation/
    ├── 06-controlled-failure/
    └── 07-cleanup/
```

## Privacy notes

- No private keys, passwords or access tokens are in this repository. `.gitignore` blocks `*.pem` and other key files.
- My AWS account ID and my public IP address are redacted in the screenshots.
- Every resource shown was deleted after the lab.

## Author

**Arslan Nagori**: final-year B.Tech Computer Science Engineering student, AWS internship at EWB Courses.
LinkedIn: [linkedin.com/in/arslannagori](https://linkedin.com/in/arslannagori)
