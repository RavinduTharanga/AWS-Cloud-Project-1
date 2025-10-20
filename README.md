# AWS-Cloud-Project-1

# 🌐 AWS Serverless Contact Form

This project is a **serverless contact form** built using **AWS services**, designed to securely collect user messages and deliver notifications via email. The frontend is hosted on **Amazon S3** with a static website configuration, and the backend is powered by **AWS Lambda**, **API Gateway**, **DynamoDB**, and **Amazon SES**.  

---

## 🚀 Features

- **Serverless architecture** — No servers to manage or scale manually.  
- **Data persistence** — Stores messages in **Amazon DynamoDB**.  
- **Email notifications** — Sends emails using **Amazon Simple Email Service (SES)**.  
- **Static web hosting** — Frontend hosted on **Amazon S3** and accessed via **Route 53**.  
- **Custom DNS** — Configured **Route 53** for custom domain and DNS resolution.  
- **Secure networking** — Lambda function runs inside a **VPC** with a **private subnet** for enhanced security.  
- **CORS enabled** — Allows cross-origin requests from the frontend domain.

---

## 🧩 Architecture

The architecture consists of the following components:

1. **Frontend (HTML/JS)** — Hosted on Amazon S3.  
2. **API Gateway** — Handles POST requests from the form submission.  
3. **AWS Lambda** — Processes form submissions, validates inputs, and triggers DynamoDB and SES.  
4. **DynamoDB** — Stores all user messages.  
5. **SES (Simple Email Service)** — Sends notification emails to the admin.  
6. **VPC & Private Subnet** — Lambda executes within a private subnet for controlled access.  
7. **Route 53** — Manages DNS and domain name resolution for the website.

---

## 🧠 How It Works

1. User fills out the contact form on the S3-hosted webpage.  
2. The form submission triggers a **POST** request to the API Gateway endpoint.  
3. API Gateway forwards the request to the **Lambda** function.  
4. Lambda validates the input, saves data to **DynamoDB**, and sends an email using **SES**.  
5. The user receives a success alert upon completion.

---

## 🛠️ Technologies Used

| Service | Purpose |
|----------|----------|
| **Amazon S3** | Static website hosting |
| **Amazon API Gateway** | REST API endpoint |
| **AWS Lambda (Python)** | Backend logic |
| **Amazon DynamoDB** | Message storage |
| **Amazon SES** | Email notifications |
| **Amazon Route 53** | DNS management |
| **Amazon VPC** | Secure network isolation |

---

## 📁 Folder Structure

├── index.html # Frontend webpage
├── script.js # Handles form submission
├── lambda_function.py # AWS Lambda backend code
├── architecture.png # AWS Lucidchart architecture diagram
└── README.md # Project documentation



---

## ⚙️ Deployment Steps

### 1. Frontend (S3)
- Upload `index.html` and `script.js` to your S3 bucket.  
- Enable static website hosting in S3.  
- Make the bucket objects public or use CloudFront for secure access.  

### 2. Backend (Lambda + API Gateway)
- Deploy the Python Lambda function.
- Connect Lambda to **API Gateway** with a POST method.
- Enable **CORS** in the API Gateway settings.
- Test the endpoint using Postman or curl.

### 3. DynamoDB
- Create a table named `ContactMessages` with `id` as the primary key.

### 4. SES Configuration
- Verify your email addresses (sender and receiver).  
- Move out of the **SES sandbox** to send to unverified emails (if needed).

### 5. VPC and Private Subnet
- Attach Lambda to a **private subnet** within your **VPC** for security.  
- Ensure Lambda has a route to the internet via **NAT Gateway** if SES/DynamoDB access is required.

### 6. Route 53
- Create a hosted zone and configure DNS records to point to your S3 website endpoint.

---

## 🧾 Example Environment Variables

| Key | Value |
|-----|-------|
| `TABLE_NAME` | ContactMessages |
| `FROM_EMAIL` | your_verified_email@example.com |
| `TO_EMAIL` | admin@example.com |

---

## 🧪 Testing
You can test the function directly in AWS Lambda Console using:

{
  "body": "{\"name\":\"John Doe\", \"email\":\"john@example.com\", \"message\":\"Hello from Lambda!\"}"
}
Contact

Author: Ravindu Tharnaga Perera
Email: ravindutharangaperera@gmail.com

Region: us-east-2

📊 Architecture Diagram

🏁 Future Improvements

Add CloudFront CDN for HTTPS and caching.

Add CAPTCHA verification to prevent spam.

Store email templates in S3 and send styled HTML emails via SES.

Use AWS CloudFormation or Terraform for infrastructure automation.

© 2025 Ravindu Tharnaga Perera. All Rights Reserved.


---

Would you like me to **add deployment commands (AWS CLI / SAM)** in the README too, so users can deploy it easily from the terminal?
