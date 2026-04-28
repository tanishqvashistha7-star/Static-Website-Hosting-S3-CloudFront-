# AWS Static Website Hosting (S3 + CloudFront)

## 📌 Overview

This project demonstrates how to host a static website on AWS using Amazon S3 and deliver it globally with low latency using CloudFront CDN.

---

## 🏗️ Architecture

* Amazon S3 (Static Website Hosting)
* CloudFront (Content Delivery Network)

Traffic Flow:
User → CloudFront → S3 Bucket

---

## ⚙️ Steps Performed

1. Created an S3 bucket with a unique name
2. Disabled Block Public Access settings
3. Uploaded website files (index.html, CSS, images)
4. Enabled Static Website Hosting in S3
5. Configured Bucket Policy to allow public read access
6. Created a CloudFront Distribution
7. Selected S3 Website Endpoint as origin
8. Enabled HTTP to HTTPS redirection
9. Waited for deployment and accessed via CloudFront domain

---

## 🛠️ Technologies Used

* AWS S3
* AWS CloudFront
* HTML, CSS

---

## 🔐 Features

* Global Content Delivery (CDN)
* Improved Website Performance
* HTTPS Enabled
* Highly Available Static Hosting

---

## 📷 Screenshots

(Add screenshots of S3 bucket, Static Hosting settings, CloudFront distribution, and output)

---

## 🚀 Outcome

Successfully hosted a static website on AWS using S3 and enhanced performance and security using CloudFront CDN.
