# Submission

Fork URL: https://github.com/ahtamsultonov/devops-lab-aws-vpc-three-tier 

## Files to commit

- [x] `notes.md` with your CIDR plan and the commands you used (optional)

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Show the route table of each tier (`aws ec2 describe-route-tables`). Which one has the internet gateway, which has the NAT, which has neither, and what does that mean for the data tier?

**Your answer:**

I created three custom route tables, one for each tier 

*Web route table* (web-rt)
```
Destination     Target
10.30.0.0/16    local
0.0.0.0/0       Internet Gateway
``` 
The web route table sends internet-bound traffic through the Internet Gateway. It is associated with web-a and web-b.

*App route table* (app-rt)
```
Destination     Target
10.30.0.0/16    local
0.0.0.0/0       NAT Gateway
```
The app route table sends outbound internet traffic through the NAT Gateway. It is associated with app-a and app-b.

*Data route table* (data-rt)
```
Destination     Target
10.30.0.0/16    local
```
The data route table has no Internet Gateway or NAT Gateway route. It is associated with data-a and data-b.

**Conclusion**
- Web uses the Internet Gateway for internet access.
- App uses the NAT Gateway for outbound internet access.
- Data has neither, so it has no direct internet access. This protects the database tier from internet exposure.

### Q2. Paste the security groups and the network ACL of the data tier. Why do you need both? Which one is stateful and what does that mean for the return traffic?

**Your answer:**

*Security Groups* 
```
- clippy-web: Allows inbound HTTP (80) and HTTPS (443) from anywhere
- clippy-app: Allows inbound traffic on port 8000 only from clippy-web.
- clippy-data: Allows inbound PostgreSQL traffic on port 5432 only from clippy-app.
```
*Data tier Network ACL* 
The custom Network ACL (acl-023901cbe45cc09c8) is associated with both data subnets. 

```
- Inbound: Allows TCP port 5432 from the two app subnets only.
- Outbound: Allows ephemeral ports (1024–65535) back to the app subnets only 
- No rule allows traffic from 0.0.0.0/0.
```
*Why do we need both?*

Security Groups and Network ACLs provide two layers of protection. Security Groups protect individual resources, while Network ACLs protect the entire subnet. This adds an extra layer of security to the data tier.

*Which one is stateful?*

Security Groups are stateful, while Network ACLs are stateless.

This means Security Groups automatically allow response traffic for an established connection. Network ACLs do not, so we must explicitly allow return traffic through outbound ephemeral ports (1024–65535).


### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

```
Akhtam@AkhtamSultonov:~/devops-lab-aws-vpc-three-tier$ 
PASS  no AWS keys in the repository
Your handle: akhtam (the checks look only at resources tagged student=akhtam)
== The VPC and its six subnets ==
PASS  exactly one VPC tagged lab=aws-vpc-three-tier and student=akhtam, a /16 in private address space
PASS  six subnets, two per tier, tagged Tier = web, app, data
PASS  each tier spans two different availability zones
PASS  subnets are /24 to /26, inside the VPC and do not overlap
PASS  only the web subnets give servers a public IP automatically
== Routes: who can reach the internet ==
PASS  web subnets: 0.0.0.0/0 goes to an internet gateway
PASS  app subnets: 0.0.0.0/0 goes to a NAT Gateway (out, not in)
PASS  data subnets: NO default route at all (no internet gateway, no NAT: not in either direction)
PASS  a NAT Gateway is available and sits in a WEB (public) subnet
PASS  the NAT Gateway and its Elastic IP are tagged student=akhtam (the teardown finds them by that tag)
PASS  an internet gateway is attached
== Security groups: each tier trusts only the one in front of it ==
PASS  security groups clippy-web, clippy-app and clippy-data exist
PASS  clippy-web: 80 and 443 from anywhere, nothing else
PASS  clippy-app: port 8000 from the clippy-web group only
PASS  clippy-data: port 5432 from the clippy-app group only
== The network ACL on the data subnets (the second lock) ==
PASS  a custom network ACL is associated with BOTH data subnets
PASS  inbound: TCP 5432 allowed from each app subnet, nothing else allowed
PASS  outbound: the replies (ephemeral ports 1024-65535) allowed to the app subnets only
PASS  no rule allows 0.0.0.0/0 on that ACL

ALL CHECKS PASSED (20/20)
```

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

```
Akhtam@AkhtamSultonov:~/devops-lab-aws-vpc-three-tier$ 
Checking account 686699774218, region us-east-1, handle akhtam
PASS  no VPC tagged student=akhtam
PASS  no NAT Gateway tagged student=akhtam (it bills every hour)
PASS  no Elastic IP tagged student=akhtam
PASS  no internet gateway, subnet or security group tagged student=akhtam

TEARDOWN VERIFIED (4/4) in account 686699774218
```
