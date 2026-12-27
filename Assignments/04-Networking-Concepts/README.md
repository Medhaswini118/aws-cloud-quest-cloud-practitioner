# 04 - Networking Concepts

**Platform:** AWS Cloud Quest – Cloud Practitioner

**Status:** Completed

## 1. Customer Scenario

Configure VPC networking components, including route tables, an Internet Gateway, and security groups, to enable secure internet connectivity between a web server and a database server.

## 2. Architecture Overview

The solution uses an Amazon VPC with separate public and private subnets.

**Network configuration:**

| Component | Configuration |
|---|---|
| VPC CIDR | `10.10.0.0/16` |
| Public subnet | `10.10.0.0/24` |
| Private subnet | `10.10.2.0/24` |
| Web server | Public subnet |
| Database server | Private subnet |
| Internet access | Internet Gateway |
| Database port | TCP 3306 |
| Web traffic | HTTP port 80 |

### Architecture Flow

Internet → Internet Gateway → Router → Public subnet (Web Server) → Private subnet (Database Server).

The web server should be able to communicate with the database server over port 3306.

## 3. AWS Services and Components

- Amazon VPC
- Subnets (Public and Private)
- Internet Gateway (IGW)
- Route Tables
- Security Groups
- Amazon EC2

## 4. Hands-on Implementation

### Step 1: Explore VPC Components

- Review the VPC configuration.
- Identify the public and private subnets.
- Understand how the Internet Gateway, router, route tables, and security groups work together.

### Step 2: Configure the Route Table

1. Open the Amazon EC2 service and select the web server instance.
2. Copy its public IPv4 address.
3. Open the web server instance's Networking tab.
4. Review its public and private IPv4 addresses.
5. Navigate to the subnet section.
6. Select the web server subnet.
7. Open the associated route table.
8. Review the existing routes.

### Step 3: Configure Internet Routing

1. Open the Routes tab.
2. Review the existing route entries.
3. Identify the route directing internet-bound traffic through the NAT Gateway.
4. Remove the NAT Gateway route as required by the lab.
5. Add a route with:
   - Destination: `0.0.0.0/0`
   - Target: Internet Gateway (IGW)
6. Save the changes.
7. Verify that the route points to the Internet Gateway.

### Step 4: Configure the Web Server Security Group

1. Return to the EC2 Instances page.
2. Select the web server instance.
3. Open the Security tab.
4. Select its associated security group.
5. Review the inbound rules.
6. Configure HTTP access on port `80` as required by the lab.

### Step 5: Configure the Database Security Group

1. Locate the database server's security group.
2. Open its inbound rules.
3. Add a rule to allow MySQL/Aurora traffic.
4. Configure:
   - Type: MySQL/Aurora
   - Protocol: TCP
   - Port: `3306`
   - Source: Web server security group
5. Save the inbound rule.

### Step 6: Review Outbound Rules

1. Open the outbound rules section.
2. Review the existing rules.
3. Configure the required outbound access according to the lab.

### Step 7: Verify Connectivity

1. Return to the EC2 Instances page.
2. Select the web server instance.
3. Copy its public IPv4 address.
4. Open the address in a browser using HTTP.
5. Review the connectivity validation diagram.
6. Confirm that the web server can connect to the database server over port `3306`.

<img width="1352" height="677" alt="Screenshot 2026-12-27 200211" src="https://github.com/user-attachments/assets/7651e7d9-4917-4cdc-ae57-84d1d347c7f9" />
<img width="1462" height="625" alt="Screenshot 2026-12-27 200626" src="https://github.com/user-attachments/assets/ac1a4419-9f58-43ef-bd1c-05ab53031b46" />
<img width="1396" height="701" alt="WhatsApp Image 2026-12-27 at 9 35 22 PM" src="https://github.com/user-attachments/assets/52d4c709-8030-4d65-94d6-4e5fe4307f55" />


## 5. Key Concepts Learned

- Amazon VPC and CIDR blocks.
- Public and private subnets.
- Internet Gateway.
- Route tables and routes.
- NAT Gateway.
- Security groups.
- Inbound and outbound rules.
- HTTP communication.
- MySQL/Aurora connectivity.
- Restricting database access using security group references.

## 6. Learning Outcome

Learned how to configure VPC networking, manage route tables, enable internet connectivity through an Internet Gateway, and control communication between web and database servers using security group rules.
