# 03 - Computing Solutions

**Platform:** AWS Cloud Quest – Cloud Practitioner

**Status:** Completed

## 1. Customer Scenario

Scale up an Amazon EC2 instance by selecting a larger instance type to improve application performance.

## 2. Objectives

- Identify EC2 instance types based on workload requirements.
- Connect to an EC2 instance and view its metadata.
- Start and stop EC2 instances.
- Change an EC2 instance type to improve computational capacity.

## 3. AWS Services and Features

- Amazon EC2
- AWS Systems Manager
- EC2 Instance Connect
- EC2 Instance Metadata
- EC2 instance types

## 4. Hands-on Implementation

### Step 1: Review EC2 Instance Details

1. Open the Amazon EC2 service.
2. Navigate to Instances.
3. Select the required EC2 instance.
4. Review its instance details.

### Step 2: Explore EC2 Instance Types

1. Open the EC2 instance types section.
2. Review the available instance types.
3. Compare instance specifications and pricing.
4. Identify a larger instance type suitable for the workload.

### Step 3: Connect to the EC2 Instance

Explore the available connection methods:

- EC2 Instance Connect
- AWS Systems Manager Session Manager
- SSH client

### Step 4: Connect Using EC2 Instance Connect

1. Select the EC2 instance.
2. Choose Connect.
3. Open the EC2 Instance Connect option.
4. Connect using the browser-based terminal.

### Step 5: Explore the Instance

Use Linux commands to interact with the instance.

Examples:

```bash
cd sample_app
ls
tail -f aws-compute-solutions.log
```

These commands help navigate directories, view files, and inspect application logs.

### Step 6: Explore Instance Metadata

- Understand how an EC2 instance can retrieve its metadata.
- Explore how instance information can be accessed and displayed.

### Step 7: Stop and Start the Instance

1. Select the EC2 instance.
2. Open Instance state.
3. Choose Stop instance.
4. Observe the public IPv4 address and public DNS address.
5. Start the instance again and observe the addresses.

### Step 8: Change the Instance Type

1. Stop the EC2 instance.
2. Navigate to the instance type settings.
3. Select a larger instance type.
4. Apply the configuration.
5. Start the instance again.

<img width="1545" height="869" alt="screenshot_20261226181938" src="https://github.com/user-attachments/assets/1a6e7d03-3aa4-46be-b85d-288db8cb5db5" />

## 5. Key Concepts Learned

- EC2 instance types and workload requirements.
- Instance specifications and pricing.
- AWS Systems Manager Session Manager.
- EC2 Instance Connect.
- SSH connectivity.
- Linux terminal commands.
- EC2 instance metadata.
- EC2 instance lifecycle management.
- Stopping and starting EC2 instances.
- Changing EC2 instance types.
- Scaling compute capacity.

## 6. Learning Outcome

Learned how to explore EC2 instance types, connect to Linux instances using different connection methods, inspect application logs and instance metadata, manage instance states, and change instance types to increase computational capacity.
