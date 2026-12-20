# ☁️ Static Portfolio Website on AWS

A modern, responsive personal portfolio website hosted securely on **Amazon Web Services (AWS)** using a **Private Amazon S3** origin, **AWS CloudFront CDN (HTTPS)** with **Origin Access Control (OAC)**, and automated **GitHub Actions CI/CD**.

### 🌐 Live Demo
🔗 [View Live Portfolio](https://d3sun3fk7pi6o3.cloudfront.net)

### 🏗️ Cloud Architecture
`User Browser (HTTPS)` ➔ `AWS CloudFront CDN` ➔ `Origin Access Control (OAC)` ➔ `Private Amazon S3 Bucket`

### ⚙️ CI/CD & Cost Governance
* **Automated Deployment:** `GitHub Push (main)` ➔ `GitHub Actions Workflow` ➔ `AWS S3 Sync`
* **Cost Management:** Configured **AWS Budgets (Zero-Spend Alert)** for ₹0 cost monitoring.

### 🛠️ Technologies & AWS Services Used
* **Cloud & CDN:** Amazon S3 (Private), AWS CloudFront, Origin Access Control (OAC)
* **CI/CD & DevOps:** GitHub Actions, AWS IAM
* **Frontend:** HTML5, CSS3, JavaScript
