# AWS Static Website Hosting with S3 + CloudFront

## Overview
This project demonstrates how to host a static website on AWS using **Amazon S3** and optionally distribute it globally using **Amazon CloudFront**.  
It is a beginner-friendly AWS hands-on project suitable for cloud portfolios.

---

## Steps

1. **Create an S3 bucket**
   - Name must be globally unique (e.g., `giselle-static-website`).
   - Disable "Block all public access".
   - Enable **Static website hosting** and set `index.html` as the root file.

2. **Upload `index.html`**
   - Upload the provided `index.html` file into the bucket.

3. **Set bucket policy**
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "PublicReadGetObject",
         "Effect": "Allow",
         "Principal": "*",
         "Action": "s3:GetObject",
         "Resource": "arn:aws:s3:::<your-bucket-name>/*"
       }
     ]
   }
