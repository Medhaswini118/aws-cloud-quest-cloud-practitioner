# 01 - Cloud Computing Essentials

**Platform:** AWS Cloud Quest – Cloud Practitioner

**Status:** Completed

## 1. Customer Scenario

The customer wants to improve website reliability by migrating to Amazon S3 static website hosting.

The website allows city residents to access a city web portal and check beach wave conditions.

## 2. Architecture Overview

The solution uses Amazon S3 to host the static website.

**Architecture flow:**

1. City residents access the city web portal.
2. The portal's static website content is hosted in an Amazon S3 bucket.
3. The S3 bucket stores the website files as objects.
4. A bucket policy provides public read-only access to the website objects.

## 3. AWS Service Used

- **Amazon S3 (Simple Storage Service):** Used to store website files and host the static website.

## 4. Hands-on Implementation Steps

### Step 1: Locate the S3 Bucket
- Open the Amazon S3 service in the AWS Console.
- Find and open the bucket created for the assignment.
- Copy the bucket name for reference.

### Step 2: Review Bucket Objects
- Open the **Objects** tab.
- Review the files available inside the bucket.
- Open objects when required and use the Actions menu to rename them.

### Step 3: Configure Public Access
- Open the bucket's **Permissions** tab.
- Locate **Block public access** settings.
- Turn off the block public access setting as required for static website hosting.

### Step 4: Configure Bucket Policy
- Navigate to **Bucket policy** under Permissions.
- Configure a policy that allows public read-only access to the required objects.
- The permission used for reading objects is `s3:GetObject`.

### Step 5: Review Encryption
- Open the **Properties** tab.
- Review the bucket's encryption details.

### Step 6: Enable Static Website Hosting
- Go to the **Properties** tab.
- Find **Static website hosting**.
- Choose **Edit** and enable static website hosting.
- Select the static hosting type.
- Configure the following documents:

| Setting | Value |
|---|---|
| Index document | `index.html` |
| Error document | `error.html` |

- Save the changes.

### Step 7: Verify Website Hosting
- Check that the bucket is configured for static website hosting.
- Copy the **Bucket website endpoint**.
- Open the endpoint in a browser to verify the website.

## 5. Key Concepts Learned

- Amazon S3 buckets and objects.
- Bucket permissions and public access settings.
- S3 bucket policies.
- The `s3:GetObject` permission.
- Bucket encryption settings.
- Static website hosting.
- Index and error documents.
- S3 website endpoints.

## 6. Learning Outcome

Learned how to configure an Amazon S3 bucket for static website hosting, review its permissions and encryption settings, configure a bucket policy, and verify the hosted website using its website endpoint.
