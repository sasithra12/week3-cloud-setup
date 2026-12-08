# Week 3 – Design a Cloud Setup

## Project Overview

This project presents a scalable and reliable cloud architecture for an online store designed to handle approximately 1,000 visitors per day.

The proposed architecture uses Amazon Web Services (AWS) to manage application hosting, database operations, file storage, traffic distribution, monitoring, security, and backups.

## Project Objectives

- Design a cloud architecture for an online store.
- Identify suitable AWS cloud services.
- Understand auto scaling and load balancing.
- Implement a backup and recovery strategy in the proposed design.
- Improve application availability, security, and scalability.

## Cloud Services Used

| AWS Service | Purpose |
|---|---|
| Amazon Route 53 | DNS and domain routing |
| Amazon CloudFront | Content delivery |
| AWS WAF | Web application protection |
| Application Load Balancer | Traffic distribution |
| Amazon EC2 | Application hosting |
| EC2 Auto Scaling | Automatic capacity adjustment |
| Amazon RDS | Relational database management |
| Amazon S3 | File and object storage |
| AWS Backup | Backup management |
| Amazon CloudWatch | Monitoring and alerts |
| AWS IAM | Identity and access management |

## Architecture

The proposed architecture follows a multi-layer cloud design.

1. Customers access the online store through a web browser.
2. Route 53 handles domain name routing.
3. CloudFront delivers cached content.
4. AWS WAF provides additional web protection.
5. Application Load Balancer distributes incoming requests.
6. EC2 Auto Scaling manages application server capacity.
7. Amazon RDS stores application data.
8. Amazon S3 stores product images and documents.
9. AWS Backup and RDS backups support data recovery.
10. CloudWatch monitors application performance.

## Key Features

- Scalable application hosting
- Load balancing
- Managed database services
- Secure object storage
- Backup and recovery planning
- Performance monitoring
- Access control and security

## Project Files

- `Week3_Cloud_Setup_Report.docx` – Detailed project report.
- `AWS_Cloud_Architecture.png` – Cloud architecture diagram.

## Learning Outcomes

Through this project, I learned how cloud services work together to support an online application. I also understood the importance of scalability, availability, load balancing, database management, storage, security, and backup strategies.

## Conclusion

This proposed AWS cloud architecture provides a flexible foundation for an online store. It supports growing customer demand while maintaining security, reliability, and efficient resource management.

---

**Internship:** Cloud Computing  
**Platform:** YuvaIntern  
**Assignment:** Week 3 – Design a Cloud Setup  
**Prepared by:** Sasithra A
