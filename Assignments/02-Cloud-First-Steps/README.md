# 02 - Cloud First Steps

**Platform:** AWS Cloud Quest – Cloud Practitioner

**Status:** Completed

## 1. Customer Scenario

Deploy a stabilization system across two Amazon EC2 instances in separate Availability Zones to improve availability.

The existing computational module needs to be migrated from on-premises infrastructure to AWS.

## 2. Architecture Overview

The solution uses two EC2 instances deployed in separate Availability Zones within the same AWS Region.

**AWS Region:** US East (N. Virginia) – `us-east-1`

| Component | Configuration |
|---|---|
| Availability Zone A | `us-east-1a` |
| Availability Zone B | `us-east-1b` |
| Compute | Amazon EC2 |
| Storage | Amazon EBS |

Each computational module runs on an EC2 instance, with its data stored in an EBS volume.

## 3. Hands-on Implementation

### Step 1: Retrieve the User Data Script

1. Open Amazon S3.
2. Find the bucket named `cloud-first-steps`.
3. Locate the `user-data.txt` file.
4. Open and review the file.
5. Download the user data script.

### Step 2: Launch the First EC2 Instance

1. Open the Amazon EC2 service.
2. Choose Launch Instance.
3. Enter an instance name.
4. Select Amazon Linux as the operating system (AMI).
5. Review the available instance types and select the recommended option.
6. Proceed without a key pair, as specified in the lab.

### Step 3: Configure Network Settings

1. Edit the network settings.
2. Select the lab VPC: `cloud-first-steps`.
3. Choose the subnet in Availability Zone `us-east-1a`.
4. Create or select the security group `lab-sg`.
5. Configure an inbound HTTP rule.

### Step 4: Configure Storage

- Keep the default storage configuration.
- The lab notes specify an 8 GiB `gp3` EBS volume.

### Step 5: Configure User Data

1. Expand Advanced Details.
2. Locate the User Data section.
3. Upload the downloaded `user-data.txt` file.

### Step 6: Launch and Verify

1. Launch the EC2 instance.
2. Copy its public IPv4 address or public DNS name.
3. Open the address in a browser using HTTP.
4. Verify that the webpage displays the instance details.

### Step 7: Launch the Second EC2 Instance

1. Repeat the EC2 launch process.
2. Use the same AWS Region.
3. Select a subnet in a different Availability Zone: `us-east-1b`.
4. Configure the required instance settings.
5. Launch the second instance.

## 4. Key Concepts Learned

- Amazon EC2 instances.
- Amazon Machine Images (AMIs).
- Instance types.
- AWS Regions and Availability Zones.
- User Data scripts.
- EC2 network configuration.
- Security groups and inbound HTTP rules.
- Amazon EBS volumes.
- Public IPv4 addresses and public DNS names.
- Deploying compute resources across multiple Availability Zones.

<img width="1545" height="869" alt="screenshot_20261226124630" src="https://github.com/user-attachments/assets/ab6b31ea-625e-4e42-a719-6b8cb3e42b11" />

## 5. Learning Outcome

Learned how to launch and configure EC2 instances, use User Data to display instance information in a browser, configure networking and storage, and deploy compute resources across separate Availability Zones.
