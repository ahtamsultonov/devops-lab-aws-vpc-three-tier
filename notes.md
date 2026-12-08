# AWS VPC - Network Plan

## 1. VPC
- Name: audit-vpc
- CIDR: 10.30.0.0/16
- Region: eu-central-1 (Frankfurt)
- Availability Zones: eu-central-1a, eu-central-1b

## 2. Subnet layout
| Subnet | CIDR          | Availability Zone | Tier |
|  ---   |  ---          |      ---          | ---  |
| web-a  | 10.30.1.0/24  | eu-central-1a     | web  |
| web-b  | 10.30.2.0/24  | eu-central-1b     | web  |
| app-a  | 10.30.11.0/24 | eu-central-1a     | app  |
| app-b  | 10.30.12.0/24 | eu-central-1b     | app  |
| data-a | 10.30.21.0/24 | eu-central-1a     | data |
| data-b | 10.30.22.0/24 | eu-central-1b     | data |

## 3. Public and private subnets
- Public: web-a, web-b
- Private: app-a, app-b, data-a, data-b

## 4. Subnet tags
- web-a, web-b: Tier = web
- app-a, app-b: Tier = app
- data-a, data-b: Tier = data

## 5. Usable IP addresses
Each /24 subnet contains 256 total IP addresses.

AWS reserves 5 addresses in each subnet.

256 - 5 = 251 usable IP addresses.

## 6. Design reasoning
A /24 provides sufficient IP capacity for workloads,
scaling, and future infrastructure changes.

A /28 provides only 11 usable IP addresses.
This could become restrictive as the application grows.

The /16 VPC provides plenty of room for additional
subnets and future infrastructure.

Only the web tier is public. The app and data tiers
remain private to reduce direct internet exposure.

The subnet address pattern identifies the tier:
1-2 = web, 11-12 = app, 21-22 = data.
